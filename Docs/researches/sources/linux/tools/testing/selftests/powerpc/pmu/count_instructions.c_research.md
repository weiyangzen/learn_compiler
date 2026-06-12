# Research: sources/linux/tools/testing/selftests/powerpc/pmu/count_instructions.c

## Purpose
Tests that the PMU can count completed instructions and that enabling/disabling counters around a known workload yields plausible values.

## Important APIs/Data Structures
Defines `setup_event()`, `test_body()`, `count_instructions()`, and `main()`. Uses `struct event` from PMU support code.

## Control Flow
The test configures a perf event, enables it around a controlled instruction loop or workload, disables/reads the event, and checks the count against expected bounds.

## Dependencies
Uses perf event helpers from `event.h`, PMU utility functions from `lib.h`, `utils.h`, and `sys/prctl.h`.

## Integration Points
Built by the PMU Makefile as a base generated program with shared `event.c`/`lib.c` support.

## Risks
Instruction counts can be affected by compiler output, CPU model, virtualization, and perf permissions. Expected ranges need enough tolerance for real hardware variation.

## Test/Build Signals
Runtime pass means the instruction event opened successfully and the measured count fell within the expected range.
