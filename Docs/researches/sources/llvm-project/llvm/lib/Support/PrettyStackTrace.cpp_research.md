# Research: sources/llvm-project/llvm/lib/Support/PrettyStackTrace.cpp

Source group: `group-006388-9b2de14c11fd`
Grouped report: `Docs/researches/groups/group-006388-9b2de14c11fd_research.md`

## `sources/llvm-project/llvm/lib/Support/PrettyStackTrace.cpp`
- Purpose: thread-local pretty stack trace registration and crash/signal reporting.
- Important symbols: `PrettyStackTraceHead`, `ReverseStackTrace`, `PrintCurStackTrace`, `CrashHandler`, `EnablePrettyStackTrace`, `EnablePrettyStackTraceOnSigInfoForThisThread`, `SavePrettyStackState`, `RestorePrettyStackState`.
- Dependencies/integration: tied to signal handling, watchdogs, Apple crash-report integration, and `raw_ostream`; used widely to annotate crashes with logical stack context.
- Risks/study notes: functionality is compiled out when `ENABLE_BACKTRACES` is off. Entry destruction must be LIFO. Signal paths try hard to avoid allocation, but Apple crash-log accumulation can still spill beyond inline storage.
