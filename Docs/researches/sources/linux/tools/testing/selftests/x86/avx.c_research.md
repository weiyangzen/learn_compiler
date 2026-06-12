# Research: sources/linux/tools/testing/selftests/x86/avx.c

## Purpose
This wrapper validates AVX-related xstate components through the shared xstate test helper.

## Important APIs/Data Structures
It calls `test_xstate()` for `XFEATURE_YMM`, `XFEATURE_OPMASK`, `XFEATURE_ZMM_Hi256`, and `XFEATURE_Hi16_ZMM`.

## Control Flow
`main()` runs the four xstate feature tests sequentially. The helper performs the substantive validation.

## Dependencies
It depends on x86_64 xstate support, `xstate.h`, and `xstate.c`. The Makefile builds it with `-mno-avx -mno-avx512f` so compiler-generated AVX does not interfere with test assumptions.

## Integration Points
The x86 Makefile registers `avx_64` and adds `xstate.c`. It is part of the broader x86 xstate preservation test family.

## Risks
Feature availability varies by CPU and kernel. Compiler flags are important because accidental AVX use outside the helper could dirty xstate unexpectedly.

## Test/Build Signals
Runtime output and skip/pass/fail status come from `test_xstate()` for each feature. Compile failures usually indicate missing xstate helper files or unsupported flags.
