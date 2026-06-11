# Research: sources/llvm-project/clang/tools/libclang/FatalErrorHandler.cpp

Source group: `group-006102-cbdfef6f0c7f`
Grouped report: `Docs/researches/groups/group-006102-cbdfef6f0c7f_research.md`

## `sources/llvm-project/clang/tools/libclang/FatalErrorHandler.cpp`
- Purpose: exposes C API helpers to install/uninstall an LLVM fatal error handler that prints a libclang-specific fatal message and aborts.
- Important symbols/config: `aborting_fatal_error_handler` writes directly to `stderr` instead of LLVM streams to avoid recursion; public extern "C" entry points replace/remove the global LLVM fatal handler.
- Dependencies/integration/risk: depends on LLVM error-handling globals; integration is process-wide, not TU-scoped. Risk is global side effects for embedders sharing LLVM with other components.
