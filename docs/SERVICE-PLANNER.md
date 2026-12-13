# tobe4home: nächster Bootstrap – Dienstplanung (CT1001)

Ursprünglicher Entwicklungsstand: 28.10.2026. Ausschließlich
Entwicklungszweig, keine stabile Veröffentlichung. Tatsächliche
Betreiber-Livebelege und noch offene Tests stehen im Abschnitt
„Historischer Live-Nachweis und Übergabe (geprüft 13.12.2026)“.

## Ziel und Grenzen

Im bestehenden, bereits lauffähigen, unprivilegierten Rocky-Linux-10-CT1001
(`tb4h-controller`) kommt das AnsibleForms-Formular
**tobe4home Dienstplanung** hinzu. Es nimmt einen deutschsprachigen
Freitextauftrag und ein explizites Dienstprofil entgegen:

- Paperless / Dokumentenverwaltung
- DNS-Filter / Pi-hole
- Filternder Web- oder Reverse-Proxy
- Mailserver

Das RTE-Playbook validiert den Input, liest die vorhandene, anonymisierte
Proxmox-Momentaufnahme aus seinem übertragenen Playbook-Verzeichnis und
liefert **nur eine gesperrte Ansible-Vorlage**. Im Ergebnis erscheint
ausschließlich der SHA-256-Fingerprint des Freitextauftrags, nicht der
Auftragstext selbst. Der AnsibleForms-Server kann Eingaben unabhängig davon
in seinen Jobdaten verarbeiten: niemals Passwörter, interne Netzadressen,
Tokens oder personenbezogene Dokumente im Formular eingeben.

**Noch nicht integriert:** LLM/KI-Chat, Modelllaufzeit, fortlaufender
Chat-Verlauf, automatische Interpretation des Auftrags, versionierte
Playbook-Generierung, Test-Gateway, Proxmox-API, OpenTofu oder Deployment.
Die Vorlage enthält absichtlich einen `ansible.builtin.fail`-Stopper;
sie ist keine lauffähige Dienstbereitstellung. Bestehende Git-Rollen sind
nur Referenzen, keine automatisch autorisierten Installationsbausteine.

## Nachrüstung auf dem vorhandenen Proxmox-Host

Diese Befehle laufen auf dem **Proxmox-Host**, nicht in CT1001:

```bash
cd /root/tobe4home-bootstrap
git switch feat/bootstrap-setup-wizard-20261027
git pull --ff-only

# Nur lesende Vorprüfung – keine neue Gastanlage:
sudo bash bootstrap/deploy-service-planner-1001.sh

# Separater, ausdrücklich bestätigter Formular-Import:
sudo bash bootstrap/deploy-service-planner-1001.sh --apply
```

Nur bei `--apply` wird die exakte Bestätigung `PLAN 1001` verlangt.
Danach werden **ausschließlich** diese neuen Dateien in das
AnsibleForms-Datenverzeichnis übertragen:

```text
/opt/ansibleforms/data/forms/tobe4home-service-plan.yml
/opt/ansibleforms/data/playbooks/tb4h-service-plan-preview.yml
```

Die bisherige `tobe4home Start`-Maske, das bestehende RTE,
MariaDB, Initialkennwort und andere Proxmox-Gäste bleiben erhalten.
Bereits vorhandene, lokal geänderte gleichnamige Dateien werden nicht
überschrieben. Ausschließlich die AnsibleForms-WebApp wird zum Laden des
neuen Formulars neu gestartet (kurze Unterbrechung möglich).

Die Einrichtungs-URL des Planers erscheint **erst nach**
AnsibleForms-/RTE-Service- und HTTPS-Healthcheck im Terminal:

```text
https://<aktuelle-CT1001-IP>/form/tobe4home-dienstplanung
```

Der Anmeldungsschritt verwendet das bestehende AnsibleForms-Konto.
Es werden keine neuen Credentials erzeugt oder angezeigt.

## Korrektur: Formular „Form not found“ nach dem ersten Import

Die anfängliche Version des Formulars enthielt die für `textarea` unter
AnsibleForms 7.4.2 **verbotenen Eigenschaften** `minLength` und
`maxLength`. Das führte trotz erfolgreicher Installation der YAML-Datei
zu einem nicht ladbaren Formular. Die zulässige neue Version entfernt die
beiden Eigenschaften. Die Schranken (15 bis 1600 Zeichen) werden
unverändert im ausschließlich lesenden RTE-Playbook geprüft.

Der aktualisierte Installer darf **nur** das unveränderte, durch den
Git-Blob `214c02698a2ea0650551317c97eee6681df62b4a`
identifizierte erste Release ersetzen. Beliebige oder lokal veränderte
Formulare blockieren die Nachrüstung. Das vorhandene Planungs-Playbook
bleibt bei identischem Inhalt unverändert.

Nach `git pull --ff-only` den selben Preview-/Apply-Pfad erneut
verwenden. Das voraussichtliche Ergebnis ist:
`TOBE4HOME_PLANNER_UPDATED=tobe4home-service-plan.yml`
und
`TOBE4HOME_PLANNER_UNCHANGED=tb4h-service-plan-preview.yml`.

**Wichtig:** Der lokale HTTPS-Healthcheck bestätigt nur die WebApp,
nicht die erfolgreiche Registrierung jedes einzelnen Formulars.
Daher ist der anschließende Browseraufruf samt RTE-Test ein eigenes
Abnahme-Gate. Auf `Form not found` keinesfalls mit Container-Neuanlage,
MariaDB-Reset oder allgemeinem `chmod -R` reagieren.

## Historischer Live-Nachweis und Übergabe (geprüft 13.12.2026)

**Belegte Durchführung auf CT1001, 28.10.2026:**
- Der erste Installer-Preview meldete `CONTROLLER_IDENTITY_VERIFIED`
  und `PREVIEW_ONLY=YES`; `--apply` wurde mit `PLAN 1001`
  ausdrücklich bestätigt.
- Der Betreiberlauf meldete für die beiden neuen Assets
  `TOBE4HOME_PLANNER_CREATED`, `TOBE4HOME_PLANNER_READY=YES`,
  `MODE=PREVIEW_ONLY`, `LLM_CONNECTED=NO`, `PROXMOX_CHANGES=0`.
  Das belegt einen Dateiimport und einen Service-Healthcheck, **keinen**
  erfolgreich ausgeführten Dienstplanungsauftrag.
- Ein danach vorgelegter RTE-Job mit `ok=6 changed=0 failed=0`
  gehörte zum **alten** Formular `tobe4home Start`
  (Play `unverbindlicher Erstüberblick`), nicht zum Dienstplaner.
- Der Browser zeigte `Form not found`. Ursache: unzulässige
  `textarea`-Eigenschaften `minLength` und `maxLength`.
  Die Korrektur samt auf das exakte erste Git-Blob beschränktem
  Upgrade-Mechanismus wurde eingecheckt und in GitHub CI getestet.
  **Ein erfolgreicher erneuter Betreiber-Apply, Browseraufruf und
  RTE-Test des korrigierten Dienstplaners ist hier nicht belegt.**

**Spätere getrennte Arbeit:** Ein eigener lokaler Chat-MVP wurde am
30.10.2026 nach einer Korrektur der Verzeichnisrechte auf demselben
CT1001 laut Betreiberprotokoll erfolgreich als `tb4h-chat`
gestartet (`TOBE4HOME_CHAT_RUNNING=YES`, systemd active,
`/api/status` erreichbar). Der MVP bleibt *loopback-only*,
`READ_ONLY_PREVIEW` und hatte **noch keinen konfigurierten LLM**.
Er bestätigt weder den Dienstplaner-RTE noch Playbook-Generierung.
Siehe [CHAT-MVP.md](CHAT-MVP.md) und
[REBOOTSTRAP-CHAT-FIRST.md](REBOOTSTRAP-CHAT-FIRST.md).

**Offene Abnahme:** Korrigiertes Formular im Browser öffnen,
einen Auftrag auf dem vorgesehenen RTE ausführen, `changed=0`
prüfen und den tatsächlichen Jobnachweis dokumentieren.
Modell-/Chat-Anbindung, versionierte Playbook-Erzeugung,
Proxmox-Freigabe/Executor, Backup/Restore und produktive
Bereitstellung bleiben eigenständige Entwicklungs- und
Genehmigungsgates. **CT1001 nicht neu installieren oder löschen.**

**Chat-Löschübergabe:** Dieser Verlauf dokumentiert erfolgreiches
read-only Onboarding, initialen Dienstplaner-Dateiimport und die
Fehlerdiagnose; den fehlenden Live-Nachtest niemals stillschweigend
als PASS verbuchen. Die Wiederaufnahme erfolgt über den hier
verlinkten Entwicklungszweig/PR #1 und die genannten Dokumente,
nicht durch Nachspielen alter Konsolenbefehle.

## Akzeptanzprüfung

1. Read-only-Vorschau zeigt `PREVIEW_ONLY=YES`.
2. `--apply` wird nur auf dem verifizierten CT1001 nach `PLAN 1001`
   angenommen und endet mit `TOBE4HOME_PLANNER_READY=YES`.
3. Im Browser ist das deutschsprachige Formular sichtbar und akzeptiert
   einen Beispielauftrag für eines der vier Profile.
4. Im RTE-Job stehen `ENTWURF – KEINE BEREITSTELLUNG`,
   die LXC-/VM-Zahlen der Bestandsaufnahme und
   `LLM ... NICHT ANGEBUNDEN`.
5. Kein Task ist `changed`, und es gibt keine Änderungen an
   bestehenden Diensten oder Gästen. Vor echten Deployments fehlen
   Datensicherung, Berechtigungsprüfung und eigene Freigabegates.

## Nächster technischer Schritt

Separates lokales, zunächst nur lesendes Modell-/Provider-Gateway und
KI-Dialog. Modellantworten dürfen ausschließlich ein streng validiertes
Planungsformat liefern; sie dürfen keine Shell-Kommandos,
Ansible-Tasks oder Proxmox-Befehle direkt ausführen. Ein gesonderter
Git-/Test-/Review-/Approval-Gateway erzeugt erst anschließend
versionierte, geprüfte Playbooks.
