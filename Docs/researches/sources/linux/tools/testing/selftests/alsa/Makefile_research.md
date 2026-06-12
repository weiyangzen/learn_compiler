# Research: sources/linux/tools/testing/selftests/alsa/Makefile

## Purpose
Builds ALSA kselftest binaries and a shared helper library against alsa-lib.

## Important APIs/Data Structures
Checks `pkg-config --exists alsa`, sets ALSA cflags/libs, adds pthread, declares generated programs (`mixer-test`, `pcm-test`, `test-pcmtest-driver`, `utimer-test`), extended programs (`libatest.so`, `global-timer`), and test files (`conf.d`, `pcm-test.conf`).

## Control Flow
Includes `../lib.mk`, builds `libatest.so` from `conf.c`, then links each C test against `libatest.so` with an rpath pointing at the output directory.

## Dependencies
Depends on alsa development headers/libs, kselftest headers, pthread, and runtime config files.

## Integration Points
This is the build integration for all ALSA tests in this subset.

## Risks
If `alsa.pc` is missing the Makefile hard-errors. Runtime linking depends on output-directory rpath and `libatest.so` being present.

## Test/Build Signals
`make` should produce the four generated tests plus `global-timer` and `libatest.so`; missing ALSA dev packages stop the build early.
