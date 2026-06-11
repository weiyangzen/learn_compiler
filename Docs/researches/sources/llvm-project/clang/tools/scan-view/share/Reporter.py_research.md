# Research: sources/llvm-project/clang/tools/scan-view/share/Reporter.py

Source group: `group-006104-c764104b4416`
Grouped report: `Docs/researches/groups/group-006104-c764104b4416_research.md`

## `sources/llvm-project/clang/tools/scan-view/share/Reporter.py`
- Purpose: defines the scan-view bug reporting model and reporter plug-in surface. `BugReport` carries `title`, `description`, and attachment `files`; `ReportFailure` is the expected error channel.
- Important symbols: `ReporterParameter`, `TextParameter`, and `SelectionParameter` generate HTML form controls and read persisted config values; `EmailReporter.fileReport()` builds a multipart email and sends via `smtplib.SMTP`; `RadarClassificationParameter` derives a default classification from bug-type text.
- Dependencies: Python stdlib `email`, `mimetypes`, `smtplib`, `os`; consumed by `ScanView.py` through `Reporter.getReporters()`.
- Integration role: only `EmailReporter()` is returned by `getReporters()`, so the web UI currently exposes email reporting only. `BugzillaReporter` is a stub and Radar-related parameter logic is effectively unused here.
- Risks: attachment code opens text files without explicit encoding; SMTP errors are collapsed into a generic `"Unable to send message via SMTP."`; HTML is interpolated directly from config values; broad `except:` blocks hide root causes.
- Study notes: the reporter contract is minimal: `getName()`, `getParameters()`, `fileReport()`. Config persistence behavior is controlled per parameter via `saveConfigValue()`.
