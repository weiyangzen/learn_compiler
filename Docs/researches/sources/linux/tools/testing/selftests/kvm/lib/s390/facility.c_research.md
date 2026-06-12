# Research: sources/linux/tools/testing/selftests/kvm/lib/s390/facility.c

## Purpose
This file defines global storage for s390 facility information used by KVM selftests. It centralizes the variables declared in `facility.h`.

## Important APIs/data structures
The file defines `u64 stfl_doublewords[NB_STFL_DOUBLEWORDS]` and `bool stfle_flag`. These represent facility-list doublewords and whether extended facility-list behavior is in use.

## Control flow
There is no executable control flow. The file only provides definitions so other translation units can link against the declared globals.

## Dependencies
It depends on `facility.h` for type declarations, array sizing, and external declarations.

## Integration points
s390 tests and helpers include `facility.h` and use these globals to store or inspect facility bits.

## Risks
Because the globals are process-wide, tests must manage initialization order and avoid stale values when multiple facility probes are performed in one process.

## Test/build signals
Build/link success confirms exactly one definition exists for these facility globals. Runtime validation is indirect through s390 facility-dependent tests.
