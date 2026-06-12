# Research: sources/llvm-project/libc/test/src/math/performance_testing/CMakeLists.txt

## Purpose
This CMake file defines the performance-testing build layer for LLVM libc math benchmarks. It creates shared timer utilities, a convenience aggregate target, the `add_perf_binary` helper, the `perf_test` header library, and individual benchmark binaries.

## Important APIs/Data Structures
- CMake targets/functions declared or used here: `libc_diff_test_utils`, `libc-math-performance-tests`, `perf_test`, `sinf_perf`, `cosf_perf`, `expm1f_perf`, `ceilf_perf`, `exp10f16_perf`, `exp2f_perf`, `exp2f16_perf`, `expf_perf`, `expf16_perf`, `fabsf_perf`, `floorf_perf`, `log10f_perf`, `log1pf_perf`, `log2f_perf`, `logf_perf`, `logbf_perf`, `nearbyintf_perf`, `rintf_perf`, `roundf_perf`, `sqrtf_perf`, `truncf_perf`, `hypotf16_perf`, `hypotf_perf`, `hypot_perf`, `fmodf_perf`, `fmod_perf`, `fmodl_perf`, `fmodf16_perf`, `fmodf128_perf`, `nearest_integer_funcs_perf`, `misc_basic_ops_perf`, `max_min_funcs_perf`, `fmul_perf`, `fmull_perf`, `sqrtf128_perf`.
- Dependency labels referenced here include: `.perf_test`, `libc.src.__support.CPP.algorithm`, `libc.src.__support.FPUtil.fp_bits`, `libc.src.__support.FPUtil.generic.fmod`, `libc.src.__support.FPUtil.generic.mul`, `libc.src.__support.macros.config`, `libc.src.__support.macros.properties.types`, `libc.src.math.ceilf`, `libc.src.math.ceilf16`, `libc.src.math.copysignf`, `libc.src.math.copysignf16`, `libc.src.math.cosf`, `libc.src.math.exp10f16`, `libc.src.math.exp2f`, `libc.src.math.exp2f16`, `libc.src.math.expf`, `libc.src.math.expf16`, `libc.src.math.expm1f`, `libc.src.math.fabsf`, `libc.src.math.fabsf16`, `libc.src.math.floorf`, `libc.src.math.floorf16`, `libc.src.math.fmaxf`, `libc.src.math.fmaxf16`, `libc.src.math.fmaximum_numf`, `libc.src.math.fmaximum_numf16`, `libc.src.math.fmaximumf`, `libc.src.math.fmaximumf16`, `libc.src.math.fminf`, `libc.src.math.fminf16`, `libc.src.math.fminimum_numf`, `libc.src.math.fminimum_numf16`, `libc.src.math.fminimumf`, `libc.src.math.fminimumf16`, `libc.src.math.fmod`, `libc.src.math.fmodf`, `libc.src.math.fmodf128`, `libc.src.math.fmodf16`, `libc.src.math.fmodl`, `libc.src.math.fmul`, and 22 more.
- `add_fp_unittest` or `add_perf_binary` is the declarative API used to bind sources, suites, dependencies, and compile options.

## Control Flow
- CMake first builds `libc_diff_test_utils`, then defines the aggregate `libc-math-performance-tests` target and the reusable `add_perf_binary` function.
- `add_perf_binary` parses arguments, resolves fully qualified dependency targets, skips binaries with missing entrypoints, creates an excluded-from-all executable, links object files plus timer utilities, and adds it to the aggregate target.
- The remainder of the file calls `add_perf_binary` for individual benchmark sources with `.perf_test`, math entrypoint dependencies, and `-fno-builtin` compile options where needed.

## Dependencies
- Depends on LLVM libc CMake helper functions such as `get_fq_target_name`, `get_fq_deps_list`, `get_object_files_for_test`, `add_fp_unittest`, `add_header_library`, and `add_entrypoint_object`-style dependency targets.
- The listed source files are integrated through `SRCS` entries and their target-specific `DEPENDS` lists.

## Integration Points
- Connects source-level tests or benchmarks to buildable CMake targets.
- Provides the bridge between math entrypoint objects under `libc.src.math.*` and either unit-test suites or standalone benchmark binaries.

## Risks
- Missing or skipped entrypoint dependencies can silently omit benchmark binaries when verbose logging is disabled.
- Source names and dependency labels must stay synchronized with actual entrypoint targets.
- Performance targets are `EXCLUDE_FROM_ALL`, so they require explicit build requests through their target names or the aggregate target.

## Test/Build Signals
- Configure signal: CMake accepts all target declarations without fatal `SRCS` or `DEPENDS` errors.
- Build signal: requested unit-test or performance targets compile and link with their listed dependencies.
- No CMake configure/build was run for this research item; observations are from static inspection of the listed source file only.
