# Research: sources/linux/tools/testing/selftests/cpufreq/Makefile

## Purpose
Registers the cpufreq shell selftest entry point and helper scripts with the kselftest framework.

## Important APIs/Data Structures
Declares TEST_PROGS := main.sh, TEST_FILES for cpu.sh, cpufreq.sh, governor.sh, module.sh, special-tests.sh, and EXTRA_CLEAN for generated result and dmesg files.

## Control Flow
lib.mk runs main.sh as the test program and stages the helper scripts beside it.

## Dependencies
Depends on bash helper files, cpufreq sysfs, kselftest lib.mk, and host tools used by the scripts.

## Integration Points
Provides the cpufreq suite entry point for targeted and top-level kselftest runs.

## Risks
Missing helper staging breaks source statements in main.sh; cleanup only removes known output files.

## Test/Build Signals
Successful selftest packaging exposes main.sh plus helpers and removes cpufreq_selftest output files on clean.
