# Research: sources/linux/tools/testing/selftests/filesystems/fat/Makefile

## Purpose
This Makefile wires FAT filesystem selftests into kselftest.

## Important APIs/Data Structures
It declares `TEST_PROGS := run_fat_tests.sh` for the shell runner and `TEST_GEN_PROGS_EXTENDED := rename_exchange` for the helper binary. `CFLAGS` adds optimization, debug info, warnings, and `$(KHDR_INCLUDES)`.

## Control Flow
The standard selftests rules come from `../../lib.mk`. The shell script is the runtime test entry point, while `rename_exchange` is built as an extended helper rather than a direct test program.

## Dependencies
It depends on the kselftest make framework, kernel headers for `renameat2` flags, and a userspace environment capable of running the shell script.

## Integration Points
The generated `rename_exchange` helper is invoked by `run_fat_tests.sh` against a mounted vfat image.

## Risks
Build success does not imply runtime support for `mkfs.vfat`, loop mounting, or sudo permissions used by the script.

## Test/Build Signals
Successful build produces `rename_exchange`; successful test execution is a zero exit from `run_fat_tests.sh`.
