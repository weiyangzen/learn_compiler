# Research: sources/linux/tools/testing/selftests/net/openvswitch/Makefile

## Purpose
This Makefile wires the Open vSwitch network selftests into the kernel selftest build system. It declares the shell test program, supporting Python file, compiler flags, cleanup targets, and shared `lib.mk` inclusion.

## Important APIs/Data Structures
Key variables are `top_srcdir`, `CFLAGS`, `TEST_PROGS`, `TEST_FILES`, and `EXTRA_CLEAN`. `TEST_PROGS := openvswitch.sh` marks the executable test. `TEST_FILES := ovs-dpctl.py` installs or stages the helper file. `EXTRA_CLEAN := test_netlink_checks` registers an additional cleanup artifact.

## Control Flow
GNU make reads this file, augments compiler flags with kernel UAPI include paths and `KHDR_INCLUDES`, then includes `../../lib.mk`, which provides common selftest build, install, run, and clean rules.

## Dependencies
It depends on the kselftest make infrastructure, the kernel source tree layout implied by `top_srcdir = ../../../../..`, and local files `openvswitch.sh` and `ovs-dpctl.py`.

## Integration Points
The file is the integration point between the Open vSwitch selftest directory and top-level kselftest automation. `lib.mk` consumes `TEST_PROGS` and `TEST_FILES` to decide what gets built or copied into the test output.

## Risks
Incorrect relative paths would break header inclusion or shared rule loading. If `openvswitch.sh` or `ovs-dpctl.py` are renamed without updating this file, selftest packaging will omit the needed artifact.

## Test/Build Signals
Build success means make accepted the variables and shared rules. Clean targets should remove `test_netlink_checks` in addition to standard artifacts.
