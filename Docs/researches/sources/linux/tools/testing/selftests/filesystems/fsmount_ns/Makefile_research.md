# Research: sources/linux/tools/testing/selftests/filesystems/fsmount_ns/Makefile

## Purpose
This Makefile builds the `fsmount_ns_test` selftest for `FSMOUNT_NAMESPACE`.

## Important APIs/Data Structures
It declares `TEST_GEN_PROGS := fsmount_ns_test`, uses kernel and tools include paths, disables optimization with `-O0` for debug-friendly tests, and links `-lcap`.

## Control Flow
The standard kselftest rules are included from `../../lib.mk`. A custom target compiles `fsmount_ns_test.c` together with `../utils.c` because the test uses namespace/capability helpers.

## Dependencies
It depends on libcap, selftests common headers, local `utils.c`, kernel headers, and compiler support for the test harness.

## Integration Points
The generated program runs as part of the filesystem selftest suite and shares utilities with other namespace mount tests.

## Risks
Missing libcap or tools include paths will break the build. Runtime kernel support for `FSMOUNT_NAMESPACE`, `statmount`, and `listmount` is checked by the test, not by the Makefile.

## Test/Build Signals
Build success creates `fsmount_ns_test`; runtime skips or failures are emitted by kselftest.
