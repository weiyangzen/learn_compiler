# Research: sources/linux/tools/testing/selftests/powerpc/eeh/Makefile

## Purpose
Registers the EEH shell selftest and support files with kselftest.

## Important APIs/Data Structures
`TEST_PROGS := eeh-basic.sh`; `TEST_FILES := eeh-functions.sh settings`; includes shared lib.mk and PowerPC flags.

## Control Flow
Make delegates install/run handling to `lib.mk`; the shell program is the runnable test entry.

## Dependencies
Depends on the EEH shell scripts, settings file, parent lib.mk, and PowerPC flags.

## Integration Points
Integrated as the `eeh` sub-suite under the PowerPC top-level Makefile.

## Risks
Only `eeh-basic.sh` is directly registered here; VF scripts may need explicit registration elsewhere to run automatically.

## Test/Build Signals
Build/install success copies scripts; runtime pass/fail comes from EEH shell exit status.
