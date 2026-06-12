# Research: sources/linux/tools/testing/selftests/filelock/Makefile

## Purpose
Build metadata for open-file-description lock selftests.

## Important APIs/Data Structures
Defines `TEST_GEN_PROGS := ofdlocks` and includes `../lib.mk`.

## Control Flow
Kselftest compiles `ofdlocks.c` into the `ofdlocks` binary.

## Dependencies
Requires compiler and libc headers with `F_OFD_*` definitions.

## Integration Points
Registers the file locking test under the filelock selftest target.

## Risks
No special build flags are set; runtime relies on `/tmp` and OFD lock kernel support.

## Test/Build Signals
Successful build creates `ofdlocks`; runtime returns zero only on all lock checks passing.
