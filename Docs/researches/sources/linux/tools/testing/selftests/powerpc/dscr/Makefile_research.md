# Research: sources/linux/tools/testing/selftests/powerpc/dscr/Makefile

## Purpose
Builds Data Stream Control Register selftests for default, explicit, inheritance, sysfs, thread, and user access behavior.

## Important APIs/Data Structures
`TEST_GEN_PROGS` lists all DSCR test binaries and includes parent selftest make rules and PowerPC flags.

## Control Flow
Generic kselftest rules compile each C file, all of which include `dscr.h` for SPR and sysfs helpers.

## Dependencies
Depends on DSCR C sources, `dscr.h`, PowerPC SPR access support, pthreads where used, and shared make infrastructure.

## Integration Points
Integrated as the `dscr` child suite under top-level PowerPC selftests.

## Risks
Tests mutate system-wide default DSCR via sysfs, so ordering and cleanup matter when multiple tests run.

## Test/Build Signals
Build success creates all DSCR binaries; runtime pass/fail comes from each harnessed program.
