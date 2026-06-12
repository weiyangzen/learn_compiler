# Research: sources/linux/tools/testing/selftests/rtc/Makefile

## Purpose
Builds the RTC kselftest program and installs its settings file.

## Important APIs/Data Structures
Sets `CFLAGS` with optimization, warnings, and kernel UAPI include path; links `-lrt -lpthread -lm`; declares `TEST_GEN_PROGS = rtctest` and `TEST_FILES := settings`.

## Control Flow
Delegates standard build/install/run rules to `../lib.mk` after defining RTC-specific program and file lists.

## Dependencies
Depends on the kselftest make framework, C compiler, realtime/pthread/math libraries, and kernel UAPI headers under `$(top_srcdir)/usr/include`.

## Integration Points
Connects `rtctest.c` into the selftests/rtc collection and ensures runtime settings are copied with the test.

## Risks
Link flags are broad for this file; environment without librt/pthread may fail. Header path must match the kernel tree being tested.

## Test/Build Signals
Build signal is successful generation of `rtctest`; runtime is managed by kselftest collection rules.
