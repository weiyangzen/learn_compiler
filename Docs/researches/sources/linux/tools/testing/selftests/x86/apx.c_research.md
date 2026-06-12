# Research: sources/linux/tools/testing/selftests/x86/apx.c

## Purpose
This tiny wrapper invokes the generic xstate test for APX extended register state.

## Important APIs/Data Structures
It includes `xstate.h` and calls `test_xstate(XFEATURE_APX)`.

## Control Flow
`main()` directly delegates to `test_xstate()` with the APX feature constant and then exits.

## Dependencies
It depends on x86 xstate helper code and kernel/hardware exposure of the APX xfeature. The Makefile links `xstate.c` into the `apx_64` target.

## Integration Points
This file is a 64-bit-only x86 selftest target registered by the x86 Makefile. It shares the common xstate validation framework with AMX and AVX tests.

## Risks
All real behavior is in `xstate.c`; this wrapper can only be as correct as the feature constant and build integration.

## Test/Build Signals
Build success requires `xstate.h` and the extra `xstate.c` input. Runtime signals are emitted by `test_xstate()`, including skips for unsupported features.
