# Research: sources/linux/tools/testing/selftests/drivers/s390x/uvdevice/Makefile

## Purpose
Architecture-gated build rules for the s390x Ultravisor device UAPI selftest.

## Important APIs/Data Structures
Checks `uname -m`, builds `TEST_GEN_PROGS := test_uvdevice` only on s390x, adds static `CFLAGS` with kernel headers and tools arch includes, and includes `../../../lib.mk`.

## Control Flow
On non-s390x hosts the Makefile defines a silent `nothing` target for all/clean/run/install. On s390x it compiles `test_uvdevice.c` as a static test binary.

## Dependencies
Requires s390x architecture, exported UAPI headers, and `tools/arch/$(ARCH)/include` for architecture definitions.

## Integration Points
Prevents irrelevant UV UAPI tests from building on other architectures while registering them in the drivers/s390x selftest subtree.

## Risks
`uname -m` gating can differ from cross-build `ARCH`; static linking can expose libc/header issues.

## Test/Build Signals
On s390x a successful build produces `test_uvdevice`; on other architectures the no-op target is expected.
