# Research: sources/linux/tools/testing/selftests/mincore/Makefile

## Purpose
This Makefile builds the mincore syscall kselftest binary.

## Important APIs/Data Structures
It adds `CFLAGS += -Wall`, declares `TEST_GEN_PROGS := mincore_selftest`, and includes `../lib.mk`.

## Control Flow
The kselftest build infrastructure compiles `mincore_selftest.c` into the generated program. There are no custom build rules.

## Dependencies
It depends on a C compiler, kselftest harness headers, and standard libc/kernel support for `mincore()` and memory mapping APIs used by the source.

## Integration Points
The Makefile registers the mincore test in the selftests tree for build and run orchestration.

## Risks
No special linker or header flags are set beyond `-Wall`, so portability depends on default environment support for the required syscalls and constants.

## Test/Build Signals
Successful build creates `mincore_selftest`. Runtime result details are emitted by the harness inside the C file.
