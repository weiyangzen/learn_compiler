# Research: sources/linux/tools/testing/selftests/acct/Makefile

## Purpose
Registers the process-accounting syscall selftest with the kselftest build system.

## Important APIs/Data Structures
Sets `TEST_GEN_PROGS := acct_syscall` and adds `-Wall`, then includes `../lib.mk`.

## Control Flow
The kselftest library make rules compile `acct_syscall.c` into a generated test program and provide run/install/clean behavior.

## Dependencies
Depends on the parent kselftest `lib.mk` and a C compiler.

## Integration Points
Integrated as the `acct` target from the top-level selftests Makefile.

## Risks
Minimal Makefile; changes mostly risk breaking kselftest variable naming.

## Test/Build Signals
`make -C tools/testing/selftests/acct` should build `acct_syscall`.
