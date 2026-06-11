# Research: sources/llvm-project/llvm/lib/Support/CrashRecoveryContext.cpp

Source group: `group-006386-663f1cbf0b47`
Grouped report: `Docs/researches/groups/group-006386-663f1cbf0b47_research.md`

## `sources/llvm-project/llvm/lib/Support/CrashRecoveryContext.cpp`
- Purpose: crash containment framework that runs callbacks and converts faults/exits into recoverable failure results.
- Important symbols/config: `CrashRecoveryContext`, `CrashRecoveryContextImpl`, `Enable/Disable`, `RunSafely`, `RunSafelyOnThread`, `HandleExit`, `isCrash`, `throwIfCrash`, thread-local `CurrentContext`.
- Dependencies: platform-specific signal/exception APIs (`sigaction`, VEH, SEH), `thread`, `Signals.h`, `ExitCodes.h`, `setjmp/longjmp`.
- Integration role: protects tooling or library callbacks from taking down the whole process, especially in interactive or batch driver contexts.
- Risks: behavior differs substantially across MSVC SEH, Windows VEH, and POSIX signals; uses `longjmp`, so normal stack unwinding/destructors inside protected regions do not run; global enable/disable is process-wide and not refcounted.
- Study notes: cleanup objects are explicit via `CrashRecoveryContextCleanup`; `RunSafelyOnThread` can isolate stack usage and preserve macOS background thread priority.
