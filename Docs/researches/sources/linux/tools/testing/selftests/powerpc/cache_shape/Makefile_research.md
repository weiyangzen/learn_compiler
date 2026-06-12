# Research: sources/linux/tools/testing/selftests/powerpc/cache_shape/Makefile

## Purpose
Builds the `cache_shape` PowerPC selftest binary.

## Important APIs/Data Structures
`TEST_GEN_PROGS := cache_shape` and includes the generic selftest make logic plus PowerPC flags.

## Control Flow
Compilation and install/run rules are inherited from `lib.mk`; no custom targets are defined.

## Dependencies
Depends on `cache_shape.c`, `../../lib.mk`, and `../flags.mk`.

## Integration Points
Connects cache-shape auxv validation into the top-level PowerPC suite.

## Risks
Small Makefile, so risk is mostly inherited flag or path breakage.

## Test/Build Signals
Build success emits `cache_shape`; runtime results come from the binary harness.
