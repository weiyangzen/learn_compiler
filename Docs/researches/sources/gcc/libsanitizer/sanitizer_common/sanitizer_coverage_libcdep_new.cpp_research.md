# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_coverage_libcdep_new.cpp

## Purpose
This file is the generic non-Fuchsia SanitizerCoverage runtime for trace-pc-guard instrumentation and the default inline counter/pc-table callbacks. It turns collected PCs into `.sancov` files and offers simple built-in dump paths for coverage instrumentation that does not supply its own callbacks.

## Important APIs/Data Structures
Important helpers are `OpenFile`, `GetCoverageFilename`, `WriteModuleCoverage`, and `SanitizerDumpCoverage`. The main state holder is `TracePcGuardController`, which stores PCs in an `InternalMmapVectorNoCtor<uptr>`. The nested `SingletonCounterCoverage` namespace holds `counters_beg`, `counters_end`, `pcs_beg`, and `pcs_end` for the inline counter fallback path.

## Control Flow
`InitializeCoverage` registers dump callbacks once per process. Guard-array constructors call `InitTracePcGuard`, which assigns indices into the PC vector, and `__sanitizer_cov_trace_pc_guard` records the previous-instruction PC only the first time a guard fires. `Dump` forwards the vector to `__sanitizer_dump_coverage`, which sorts PCs, resolves module bases and names, and writes one `.sancov` file per loaded module. `Reset` zeroes the vector, and the singleton counter path dumps raw 8-bit counters or pc tables to user-specified output files at exit.

## Dependencies
The file depends on `sancov_flags.h`, internal allocators, common file I/O, stacktrace utilities, `GetModuleAndOffsetForPc`, `common_flags()`, and the sanitizer interface export macros.

## Integration Points
Compiler instrumentation calls the weak exported callbacks in this file unless a consumer provides stronger definitions. The runtime also exposes `__sanitizer_cov_dump`, `__sanitizer_cov_reset`, and the default inline counter hooks for fuzzing and offline coverage collection workflows.

## Risks
The design assumes module naming and address resolution remain stable until dump time; the file explicitly prints an error when a PC becomes unknown, such as after `dlclose`. Output correctness also depends on `coverage_dir`, `cov_8bit_counters_out`, and `cov_pcs_out` being configured sanely. On Apple and Windows the stack-depth weak symbol is omitted because exported `thread_local` support is not uniform.

## Test/Build Signals
The file is compiled only when `!SANITIZER_FUCHSIA`. The one-time `coverage_enabled` guard, the file-write logging path, and the presence of weak default callbacks are strong signals that this file is meant to be the fallback implementation rather than the only possible sancov runtime.
