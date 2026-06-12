# Research: sources/linux/tools/testing/selftests/drivers/net/bonding/Makefile

## Purpose
registers the bonding selftest scripts and shared topology/helper files with kselftest so mode, LACP, failover, netconsole, and address-list cases are installed together.

## Important APIs/Data Structures
- Make variables: `TEST_PROGS := \`, `TEST_FILES := \`, `TEST_INCLUDES := \`, `include ../../../lib.mk`.

## Control Flow
The kselftest build includes this Makefile, expands the test and helper variables, builds generated binaries or objects, installs listed scripts/data files, and passes control to included common rules.

## Dependencies
- `TEST_PROGS := \`
- `TEST_FILES := \`
- `TEST_INCLUDES := \`
- `include ../../../lib.mk`

## Integration Points
Integrates with kselftest common Makefile rules and controls what downstream selftest runners build, install, and execute for this directory.

## Risks
These scripts require root privileges, network namespace support, bonding driver features, veth behavior that matches kernel expectations, and careful cleanup; timing-sensitive failover checks can be flaky on slow or overloaded systems.

## Test/Build Signals
Build signal is `make -C tools/testing/selftests ...` including this directory and installing every listed `TEST_PROGS`, `TEST_FILES`, `TEST_GEN_FILES`, and `TEST_INCLUDES` entry.
