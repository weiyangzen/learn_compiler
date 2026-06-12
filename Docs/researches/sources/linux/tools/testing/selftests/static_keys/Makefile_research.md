# Research: sources/linux/tools/testing/selftests/static_keys/Makefile

## Purpose
This Makefile registers the static keys module selftest script without building any binaries.

## Important APIs/data structures
- Defines an empty `all` target so argument-less make does not run tests.
- Declares `TEST_PROGS := test_static_keys.sh`.
- Includes `../lib.mk`.

## Control flow
The only local control is the no-op `all` target. Test execution and installation are delegated to `lib.mk`.

## Dependencies
It depends on common kselftest make rules and the shell script. Runtime dependencies are kernel modules, not build artifacts.

## Integration points
The kselftest framework sees `test_static_keys.sh` as the static keys test program.

## Risks
Since no binary is built, missing runtime modules are discovered only when the script runs.

## Test/build signals
Build signal is effectively no-op success. Runtime signal comes from `test_static_keys.sh`, including skip when modules are unavailable.
