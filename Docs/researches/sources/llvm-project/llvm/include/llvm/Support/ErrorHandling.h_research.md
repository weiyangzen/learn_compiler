# Research: sources/llvm-project/llvm/include/llvm/Support/ErrorHandling.h

Source group: `group-006233-90609669b769`
Grouped report: `Docs/researches/groups/group-006233-90609669b769_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/ErrorHandling.h`
- Purpose: process-level fatal error infrastructure, separate from recoverable `Error`/`Expected`.
- Important symbols: `fatal_error_handler_t`, `install_fatal_error_handler`, `remove_fatal_error_handler`, `ScopedFatalErrorHandler`, `reportFatalInternalError`, `reportFatalUsageError`, bad-allocation handler APIs, `report_bad_alloc_error`, and macro `llvm_unreachable`.
- Dependencies/integration: relies on `Compiler.h`; other subsystems use this when they cannot reasonably propagate failure through `Error` or diagnostics.
- Risks/study notes: installed handlers own logging responsibility and returning still exits; comments explicitly warn against throwing through unknown LLVM frames; `llvm_unreachable` changes meaning by build mode and `LLVM_UNREACHABLE_OPTIMIZE`, becoming UB-as-optimizer-hint in some release configurations.
