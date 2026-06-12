# Research: sources/linux/tools/testing/selftests/tpm2/Makefile

## Purpose
This Makefile registers TPM2 shell test entry points and Python helper files with kselftest.

## Important APIs and Data Structures
`TEST_PROGS` includes `test_smoke.sh`, `test_space.sh`, and `test_async.sh`. `TEST_PROGS_EXTENDED` includes `tpm2.py` and `tpm2_tests.py`. It includes `../lib.mk` for common selftest behavior.

## Control Flow
The build/run flow is mostly inherited: shell scripts are runnable tests, while the Python modules are copied as support files for those scripts.

## Dependencies
It depends on the common kselftest Makefile and the Python and shell files in this directory.

## Integration Points
It integrates TPM2 unittest-based coverage into kselftest without compiling C binaries.

## Risks
The Makefile does not validate Python syntax at build time. Test availability depends on device nodes and TPM version checks inside the shell wrappers.

## Test/Build Signals
A successful selftest install/run includes the three shell scripts and two Python support files. Runtime pass/fail is emitted by `python3 -m unittest` invoked by the scripts.
