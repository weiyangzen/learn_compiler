# Research: sources/linux/tools/testing/selftests/cachestat/Makefile

## Purpose
This Makefile builds the cachestat syscall selftest.

## Important APIs/data structures
- `TEST_GEN_PROGS := test_cachestat` declares the generated test binary.
- Adds `$(KHDR_INCLUDES)` and `-Wall` to `CFLAGS`.
- Links with `-lrt`.
- Includes common kselftest `../lib.mk`.

## Control flow
Make sets the program list and flags, then delegates build/install/run rules to `lib.mk`.

## Dependencies
The file depends on kernel UAPI headers exposing cachestat definitions, librt availability, and the common kselftest build framework.

## Integration points
It integrates `test_cachestat.c` into targeted and top-level kselftest builds.

## Risks
- Older headers or libc environments may not expose required syscall definitions without local fallbacks in the C file.
- `-lrt` assumptions may differ across libc implementations.

## Test/build signals
Build signal is successful creation of `test_cachestat`. Runtime signal is reported by the C test under kselftest.
