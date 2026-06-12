# Research: sources/linux/tools/testing/selftests/filesystems/open_tree_ns/Makefile

## Purpose
This Makefile builds the `open_tree_ns_test` selftest for `OPEN_TREE_NAMESPACE`.

## Important APIs/Data Structures
It declares `TEST_GEN_PROGS := open_tree_ns_test`, includes kernel/tools headers, uses `-O0 -g`, and links libcap.

## Control Flow
The shared selftest rules come from `../../lib.mk`. A custom rule links `open_tree_ns_test.c` with `../utils.c`.

## Dependencies
It depends on libcap, local namespace utilities, kernel headers, and the kselftest build infrastructure.

## Integration Points
The generated test validates open_tree namespace behavior and statmount/listmount introspection.

## Risks
Build success does not imply runtime support for `OPEN_TREE_NAMESPACE`, which the test detects and skips.

## Test/Build Signals
Build produces `open_tree_ns_test`; runtime status comes from `kselftest_harness.h`.
