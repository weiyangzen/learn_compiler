# Research: sources/linux/tools/testing/selftests/x86/bugs/Makefile

## Purpose
This Makefile registers Python-based x86 CPU bug mitigation tests with kselftest.

## Important APIs/Data Structures
`TEST_PROGS` lists `its_sysfs.py`, `its_permutations.py`, `its_indirect_alignment.py`, and `its_ret_alignment.py`. `TEST_FILES` lists the shared helper `common.py`.

## Control Flow
The file only declares test scripts and includes `../../lib.mk`, which handles install and execution conventions for scripts and supporting files.

## Dependencies
It depends on Python, the listed scripts, `common.py`, and the shared kselftest library installation path expected by those scripts.

## Integration Points
It integrates the ITS mitigation tests into the x86 selftest hierarchy and ensures the helper module is available beside the test scripts.

## Risks
The Makefile has no local dependency checks for optional Python packages; individual scripts handle those at runtime.

## Test/Build Signals
Selftest install should copy the four executable scripts and `common.py`. Runtime pass/skip/fail is reported by Python `ksft` helpers.
