# Research: sources/linux/tools/testing/selftests/drivers/net/netconsole/Makefile

## Purpose
This Makefile registers netconsole selftest scripts and their shell-library dependencies with the kselftest build system.

## Important APIs/Data Structures
`TEST_INCLUDES` lists shared shell libraries, including `../../../net/lib.sh` and `../lib/sh/lib_netcons.sh`. `TEST_PROGS` lists runnable netconsole tests, including basic, cmdline, fragmented message, overflow, resume, sysdata, and torture scripts.

## Control Flow
The Makefile declares test metadata and includes `../../../lib.mk`, which handles installation and execution conventions for kselftest.

## Dependencies
It depends on the kselftest `lib.mk` infrastructure and the listed scripts/libraries existing at relative paths.

## Integration Points
This file is the build-system integration point for the netconsole test directory.

## Risks
The listed `netcons_torture.sh` is part of the test program list even though it is not in this work item. Missing files or stale `TEST_INCLUDES` paths would break install/run targets.

## Test/Build Signals
Signals are successful kselftest make processing and inclusion of the listed scripts in generated test runs.
