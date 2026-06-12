# Research: sources/linux/tools/testing/selftests/capabilities/Makefile

## Purpose
This Makefile builds the Linux capabilities selftests for exec and capability validation.

## Important APIs/data structures
- `TEST_GEN_FILES := validate_cap` builds the helper executable.
- `TEST_GEN_PROGS := test_execve` builds the main test.
- `CFLAGS` include optimization, debug info, GNU99, warnings, and kernel header includes.
- `LDLIBS` link against `libcap-ng`, `librt`, and `libdl`.
- Includes common kselftest `../lib.mk`.

## Control flow
Make declares helper and test binaries, sets compile/link flags, and delegates rules to the kselftest library makefile.

## Dependencies
The file depends on libcap-ng development headers/libraries, kernel headers, and kselftest build infrastructure.

## Integration points
It integrates `test_execve.c` and `validate_cap.c` into the kselftest capabilities suite.

## Risks
- Missing `libcap-ng` causes build failure.
- Dynamic loading/linker differences can affect `-ldl`/capability test behavior.

## Test/build signals
Build signal is successful creation of both `test_execve` and `validate_cap`. Runtime signal is the main test executing the helper under multiple capability states.
