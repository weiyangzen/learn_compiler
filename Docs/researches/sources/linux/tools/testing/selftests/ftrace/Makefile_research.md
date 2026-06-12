# Research: sources/linux/tools/testing/selftests/ftrace/Makefile

## Purpose
Registers ftrace shell tests, KTAP wrapper, support files, and the `poll` helper in kselftest.

## Important APIs/Data Structures
Declares `TEST_PROGS_EXTENDED := ftracetest`, `TEST_PROGS := ftracetest-ktap`, `TEST_FILES := test.d settings`, `TEST_GEN_FILES := poll`, and extra log cleanup.

## Control Flow
Leaves `all:` empty before relying on `../lib.mk` for generated helper builds and install behavior.

## Dependencies
Requires shell test tree `test.d`, settings file, and C compiler for `poll.c`.

## Integration Points
The KTAP wrapper is what the kselftest runner invokes; `ftracetest` remains available for direct use.

## Risks
The entire `test.d` directory must be installed; missing helper functions break runtime discovery.

## Test/Build Signals
Build creates `poll`; `make clean` removes generated logs under the output directory.
