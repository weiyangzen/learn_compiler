# Research: sources/llvm-project/llvm/include/llvm/Support/Signals.h

Source group: `group-006236-e0573864522b`
Grouped report: `Docs/researches/groups/group-006236-e0573864522b_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/Signals.h`
- Purpose: process-wide signal/crash/interrupt handling API for cleanup, stack traces, file removal, info/pipe hooks, and crash-time callbacks.
- Key symbols: `RunInterruptHandlers`, `RemoveFileOnSignal`, `PrintStackTraceOnErrorSignal`, `DisableSystemDialogsOnCrash`, `PrintStackTrace`, `AddSignalHandler`, `SetInterruptFunction`, `SetInfoSignalFunction`, `SetOneShotPipeSignalFunction`, `CleanupOnSignal`, `unregisterHandlers`.
- Dependencies/integration/risk: heavily platform-conditioned, with extra debug-location tracking helpers behind `LLVM_ENABLE_DEBUGLOC_TRACKING_ORIGIN`. Risks: signal handlers have reentrancy constraints, much state is global/process-wide, and registration order matters, especially for one-shot pipe handling.
