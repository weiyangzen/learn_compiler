# Research: sources/linux/tools/testing/selftests/arm64/fp/sve-probe-vls.c

## Purpose
Enumerates supported SVE vector lengths by attempting to set each possible VQ and verifying the resulting architectural `rdvl` value.

## Important APIs/Data Structures
Uses `prctl(PR_SVE_SET_VL)`, `sve_vl_from_vq()`, `sve_vq_from_vl()`, and `rdvl_sve()`. Reports through kselftest helpers.

## Control Flow
`main()` checks SVE availability, iterates from minimum to maximum SVE VQ, requests each vector length, reads back the architectural length, and reports whether the returned value is valid and consistent.

## Dependencies
Depends on SVE HWCAP, `asm/sigcontext.h` vector-length macros, `rdvl.h`/`rdvl.S`, and `kselftest.h`.

## Integration Points
Useful as a focused probe complementing `vec-syscfg.c` and `fp-stress` VL discovery.

## Risks
The test directly mutates the current process SVE VL. Unsupported requested values may be rounded by the kernel, so checks must distinguish unsupported lengths from real failures.

## Test/Build Signals
Build requires `rdvl.S`. Runtime uses kselftest plan/results and skips if SVE is unavailable.
