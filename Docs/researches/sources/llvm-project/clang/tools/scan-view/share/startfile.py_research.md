# Research: sources/llvm-project/clang/tools/scan-view/share/startfile.py

Source group: `group-006104-c764104b4416`
Grouped report: `Docs/researches/groups/group-006104-c764104b4416_research.md`

## `sources/llvm-project/clang/tools/scan-view/share/startfile.py`
- Purpose: cross-platform “open this file/URL with the system default app” helper used by scan-view’s `/open/<report>` endpoint.
- Important symbols: `BaseController`, `Controller`, platform-specific `Start`, Unix `KfmClient`, `detect_desktop_environment()`, `register_X_controllers()`, `get()`, and module-level `open()`.
- Dependencies: `os`, `sys`, `subprocess`, `webbrowser`; on Unix it probes `kde-config`, `xprop`, and command availability via `webbrowser._iscommand`.
- Integration role: `ScanView.py` imports this module and calls `startfile.open(file)` to open the source file behind an analyzer report.
- Risks: visible Python-2 compatibility baggage (`basestring`, `WindowsError`, `commands.getoutput`) makes Python-3 portability fragile; it depends on private `webbrowser._iscommand`; subprocess launching behavior varies by desktop environment and may silently fail.
- Study notes: `_open` is resolved at import time based on platform and `DISPLAY`, so behavior is environment-sensitive before any explicit call sites run.
