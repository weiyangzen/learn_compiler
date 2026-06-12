# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_coverage_libcdep_new.cpp

## Purpose
This non-Fuchsia source implements libc-dependent sanitizer coverage collection and `.sancov` dumping for trace-pc-guard and default 8-bit counter/pc-table modes.

## Important APIs/data structures
Key helpers include `OpenFile`, `GetCoverageFilename`, `WriteModuleCoverage`, and `SanitizerDumpCoverage`. `TracePcGuardController` manages guard indices and an `InternalMmapVectorNoCtor<uptr>` of hit PCs. `SingletonCounterCoverage` stores singleton counter and pc-table ranges. Exports include the usual `__sanitizer_cov_*` callbacks plus weak load/store/comparison hooks and weak `__sancov_lowest_stack`.

## Control flow
`InitializeCoverage` registers dump callbacks once. Guard initialization lazily initializes sancov flags, assigns one-based guard indices, and resizes the PC vector. Trace callbacks store the previous-instruction PC only once per guard. Dumping sorts PCs, resolves each PC to a module and offset, groups by module base, and writes one `.sancov` file per module with the magic header. Counter coverage writes raw counter and pc-table ranges to configured output paths at exit.

## Dependencies
The file is excluded on Fuchsia. It depends on `sancov_flags.h`, allocator internals, atomics, common runtime helpers, stacktrace PC adjustment, file APIs, module resolution via `GetModuleAndOffsetForPc`, common flags, `Atexit`, and die callbacks.

## Integration points
Compiler-generated sanitizer coverage callbacks call the exported functions. Fuzzer and sanitizer runtimes use `InitializeCoverage` and common flags such as `coverage_dir`, `cov_8bit_counters_out`, and `cov_pcs_out`.

## Risks
Coverage dumping depends on module lookup; `dlclose` can yield unknown PCs. The reset path assumes `pc_vector` is initialized and has storage. Counter singleton support stores only one global range, so multiple independent ranges may not be represented. File errors are reported but do not fully recover coverage.

## Test/build signals
Signals include coverage tests for trace-pc-guard, reset, per-module `.sancov` output, 8-bit counters and pc-table dumping, stack-depth weak symbol linking, and non-Fuchsia platform builds including Apple and Windows exclusions.
