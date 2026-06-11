# Research: sources/llvm-project/llvm/include/llvm-c/ErrorHandling.h

Source group: `group-006149-3ba83ecd20c5`
Grouped report: `Docs/researches/groups/group-006149-3ba83ecd20c5_research.md`

## `sources/llvm-project/llvm/include/llvm-c/ErrorHandling.h`
- Purpose: process-level fatal-error hooks for LLVM’s C API users.
- Important symbols: `LLVMFatalErrorHandler`, `LLVMInstallFatalErrorHandler`, `LLVMResetFatalErrorHandler`, `LLVMEnablePrettyStackTrace`.
- Dependencies/integration: grouped into the same error-handling docs as `Error.h`, but this is for fatal process behavior rather than recoverable `LLVMErrorRef` values.
- Risks/study notes: these APIs affect global runtime state; installing handlers in embedders or multicomponent tools can create cross-library coordination issues. Pretty stack trace setup also changes crash-time behavior.
