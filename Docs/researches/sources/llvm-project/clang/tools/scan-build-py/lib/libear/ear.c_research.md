# Research: sources/llvm-project/clang/tools/scan-build-py/lib/libear/ear.c

Source group: `group-006102-cbdfef6f0c7f`
Grouped report: `Docs/researches/groups/group-006102-cbdfef6f0c7f_research.md`

## `sources/llvm-project/clang/tools/scan-build-py/lib/libear/ear.c`
- Purpose: shared-library interposer that logs process-creation calls by overriding `exec*` and `posix_spawn*` functions via dynamic linker preload mechanisms.
- Important symbols/config: uses generated `config.h` to compile only supported hooks; captures/restores `INTERCEPT_BUILD_TARGET_DIR` and preload-related env vars (`LD_PRELOAD` or `DYLD_INSERT_LIBRARIES` plus Darwin flat-namespace flag); `bear_report_call` appends records to per-process `.cmd` files using control-character separators; `DLSYM` resolves the next real libc symbol via `RTLD_NEXT`.
- Dependencies/integration/risk: integrates with scan-build interception via environment injection and the generated `libear` binary. Risks are significant: interposition is process-global, heavily environment-dependent, uses `exit(EXIT_FAILURE)` on many internal errors, and must carefully avoid infinite recursion or corrupting child-process environments.
