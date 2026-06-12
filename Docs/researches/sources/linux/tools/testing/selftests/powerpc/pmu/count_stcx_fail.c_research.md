# Research: sources/linux/tools/testing/selftests/powerpc/pmu/count_stcx_fail.c

## Purpose
Tests PMU events that count failed store-conditional (`stcx`) operations.

## Important APIs/Data Structures
Defines event codes `PM_MRK_STCX_FAIL` and `PM_STCX_FAIL`, plus `setup_event()`, `test_body()`, `count_ll_sc()`, and `main()`.

## Control Flow
The test sets up the appropriate PMU event, runs a load-linked/store-conditional workload designed to fail at a known rate, reads the counter, and validates the observed failures.

## Dependencies
Uses PMU event/lib helpers, `utils.h`, `sys/prctl.h`, and linked assembly/workload support from the PMU Makefile.

## Integration Points
Built as a base PMU selftest and validates both marked and unmarked store-conditional failure event behavior.

## Risks
Event encodings and availability are CPU-specific. The workload must reliably induce failures, or the counter check may be noisy.

## Test/Build Signals
Pass means the relevant PMU event can be opened and counts failed store-conditionals within expected bounds.
