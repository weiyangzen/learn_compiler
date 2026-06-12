# Research: sources/linux/tools/testing/selftests/drivers/net/netdevsim/Makefile

## Purpose
This Makefile declares the netdevsim driver selftest suite to kselftest. It groups devlink, ethtool, FIB, nexthop, psample, traffic-control, peer-link, and UDP tunnel tests that exercise simulated network device driver behavior.

## Important APIs/data structures
The key kselftest variables are `TEST_PROGS` and `TEST_FILES`. `TEST_PROGS` lists executable shell tests, while `TEST_FILES` exposes `ethtool-common.sh` as a support file for ethtool-related tests.

## Control flow
There is no runtime control flow in the Makefile. kselftest infrastructure reads the variables, copies or runs the listed programs, and includes `../../../lib.mk`.

## Dependencies
The Makefile depends on the common selftest `lib.mk` and on all listed shell scripts being executable or runnable in the selftest environment. Runtime dependencies are declared in the individual scripts.

## Integration points
It is the suite-level registration point for netdevsim tests under `tools/testing/selftests/drivers/net/netdevsim`. Removing a script from `TEST_PROGS` would exclude it from normal kselftest execution even if the source remains present.

## Risks
The list is order-sensitive only insofar as users may expect deterministic kselftest output. Missing support files, especially `ethtool-common.sh`, would break multiple tests.

## Test/build signals
Build integration is signaled by successful inclusion of `../../../lib.mk`. Runtime signal is whether `make -C tools/testing/selftests TARGETS=drivers/net/netdevsim run_tests` discovers the listed programs.
