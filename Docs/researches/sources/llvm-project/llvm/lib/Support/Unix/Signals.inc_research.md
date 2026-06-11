# Research: sources/llvm-project/llvm/lib/Support/Unix/Signals.inc

Source group: `group-006391-1cfcfd1bd261`
Grouped report: `Docs/researches/groups/group-006391-1cfcfd1bd261_research.md`

## `sources/llvm-project/llvm/lib/Support/Unix/Signals.inc`
- Purpose: Unix signal-handling support for cleanup-on-signal, interrupt/info callbacks, one-shot SIGPIPE handling, and crash stack traces.
- Important symbols/config: `RegisterHandlers`, `SignalHandler`, `InfoSignalHandler`, `FileToRemoveList`, `CleanupOnSignal`, `AddSignalHandler`, `PrintStackTrace`, `PrintStackTraceOnErrorSignal`; signal sets `IntSigs`, `KillSigs`, `InfoSigs`; `ENABLE_BACKTRACES`, `HAVE_SIGALTSTACK`, platform backtrace branches.
- Dependencies: POSIX `sigaction/sigprocmask/sigaltstack`, `backtrace`/`_Unwind_Backtrace`, `dl_iterate_phdr`/`dladdr`, `ManagedStatic`, LLVM demangling and symbolizer helpers.
- Integration role: central crash/interrupt infrastructure for many LLVM tools, including temporary-file cleanup and developer-oriented stack dumps.
- Risks: signal-safety constraints dominate design; some operations are only “best effort” safe; handler registration and cleanup can race with signal delivery; platform-specific re-raise logic is complex, especially Linux siginfo preservation and S/390 quirks.
- Study note: the comments are part of the implementation contract here; they explain why atomics, no allocation in handlers, and alt-stack setup matter.
