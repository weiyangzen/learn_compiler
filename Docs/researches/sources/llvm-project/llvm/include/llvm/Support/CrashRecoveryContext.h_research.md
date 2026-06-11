# Research: sources/llvm-project/llvm/include/llvm/Support/CrashRecoveryContext.h

Source group: `group-006232-e67690ded611`
Grouped report: `Docs/researches/groups/group-006232-e67690ded611_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/CrashRecoveryContext.h`
- Purpose: crash-containment API for running code in a recoverable context with optional resource cleanup registration.
- Important symbols: `CrashRecoveryContext`, `RunSafely`, `RunSafelyOnThread`, `RunSafelyOnNewStack`, `HandleExit`, `RetCode`, `DumpStackAndCleanupOnFailure`; cleanup hierarchy `CrashRecoveryContextCleanup`, `CrashRecoveryContextCleanupBase`, destructor/delete/release-ref cleanup classes, and `CrashRecoveryContextCleanupRegistrar`.
- Dependencies: `STLFunctionalExtras.h` for `function_ref`, `Compiler.h`.
- Integration role: infrastructure for tools or subsystems that need best-effort isolation around crashing work while still reclaiming resources.
- Risks: API explicitly says recovery is best-effort and platform-dependent; after `RunSafely` returns `false`, program state should be treated as compromised; manual cleanup registration is needed because normal destructors may not run on crash.
- Study notes: the registrar pattern is the key design point; understand how `GetCurrent()` gates cleanup creation and how cleanups are detached on normal scope exit.
