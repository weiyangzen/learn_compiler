# Research: sources/linux/tools/testing/selftests/thermal/intel/power_floor/Makefile

## Purpose
Conditionally builds the Intel power floor thermal selftest on native x86 builds.

## Important APIs/Data Structures
Normalizes `ARCH` to x86, declares `TEST_GEN_PROGS := power_floor_test` only for x86, and includes `../../../lib.mk`.

## Control Flow
Make evaluates `CROSS_COMPILE` and `ARCH`; if eligible, the common kselftest rules compile and expose the test binary.

## Dependencies
Depends on native x86 build context and the thermal selftest `lib.mk` include path.

## Integration Points
Integrates with the Intel thermal selftest subtree while avoiding cross-compile/non-x86 builds.

## Risks
The conditional can silently skip the test on unsupported architectures, which is intended but can surprise broad build dashboards.

## Test/Build Signals
Build signal is presence of `power_floor_test` under x86 native builds; no binary is expected otherwise.
