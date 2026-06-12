# Research: sources/llvm-project/libc/test/src/math/exhaustive/CMakeLists.txt

## Purpose
Defines the CMake build graph for the LLVM libc math exhaustive test suite covered by this work item. It creates the `libc_math_exhaustive_tests` suite, the shared `exhaustive_test` header target, and per-function floating-point unit-test targets for exhaustive validation sources.

## Important APIs/Data Structures
- Header libraries: `exhaustive_test`.
- Exhaustive unit-test targets declared in this file include 49 `add_fp_unittest` blocks; listed targets include `sqrtf_test`, `rsqrtf_test`, `sinf_test`, `sinf_float_test`, `sinpif_test`, `cosf_test`, `cosf_float_test`, `cospif_test`, `sincosf_test`, `tanf_test`, `tanpif_test`, `erff_test`, `expf_test`, `exp2f_test`, `exp2m1f_test`, `exp10f_test`, `exp10m1f_test`, `expm1f_test`, `fmabf16_test`, `logf_test`, `log10f_test`, `log1pf_test`, `log2f_test`, `hypotbf16_test`, `hypotf_test`, `hypotf16_test`, `atan2f16_test`, `fmod_generic_impl_test`, `fmodf16_test`, `fmodbf16_test`, and additional targets later in the file.
- Build properties observed in this file include `NO_RUN_POSTBUILD` on 49 targets and `NEED_MPFR` on 49 targets.

## Control Flow
CMake first creates the exhaustive suite, then declares the shared header target, then registers each exhaustive source as a separate floating-point unit test. Each block binds one source file, its libc implementation dependency, MPFR requirement, and pthread linkage where needed.

## Dependencies
- Dependency labels referenced directly include `.h`, `libc.src.__support.CPP.type_traits`, `libc.src.__support.FPUtil.fp_bits`, `libc.src.__support.macros.properties.types`, `.cpp`, `libc.src.math.sqrtf`, `libc.src.math.rsqrtf`, `libc.src.math.sinf`, `libc.src.__support.math.sincosf_utils`, `libc.src.math.sinpif`, `libc.src.math.cosf`, `libc.src.math.cospif`, `libc.src.math.sincosf`, `libc.src.math.tanf`, `libc.src.math.tanpif`, `libc.src.math.erff`, `libc.src.math.expf`, `libc.src.math.exp2f`, `libc.src.math.exp2m1f`, `libc.src.math.exp10f`, `libc.src.math.exp10m1f`, `libc.src.math.expm1f`, `libc.src.math.fmabf16`, `libc.src.__support.FPUtil.bfloat16`, `libc.src.math.logf`, `libc.src.math.log10f`, `libc.src.math.log1pf`, `libc.src.math.log2f`, `libc.src.math.hypotbf16`, `libc.src.math.hypotf`, `libc.src.math.hypotf16`, `libc.src.math.atan2f16`, `libc.src.__support.FPUtil.manipulation_functions`, `libc.src.__support.FPUtil.generic.fmod`, `libc.src.math.fmodf16`, `libc.src.math.fmodbf16`, `libc.src.math.coshf`, `libc.src.math.sinhf`, `libc.src.math.tanhf`, `libc.src.math.acoshf`, plus additional libc dependency labels in the same file.
- The file depends on LLVM libc CMake helper commands such as `add_libc_exhaustive_testsuite`, `add_header_library`, and `add_fp_unittest`.

## Integration Points
This file is the integration point that makes the exhaustive C++ sources visible to the libc test build. The shared `.exhaustive_test` target connects the common threaded range runner to all per-function exhaustive tests.

## Risks
- Exhaustive tests are marked `NO_RUN_POSTBUILD`, so a successful build does not imply they have executed.
- MPFR and pthread availability are build prerequisites for most targets.
- Dependency labels must stay aligned with the source includes; stale labels will fail at configure or build time.

## Test/Build Signals
- Positive signal: configure should accept every `add_fp_unittest` block and build the named targets.
- Runtime signal: the generated tests print range progress and pass/fail summaries when executed manually or by the exhaustive suite driver.
- This report is based only on the listed CMake source file, not on external CMake modules.
