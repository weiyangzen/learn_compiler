# Research: sources/linux/tools/testing/selftests/powerpc/pmu/ebb/cycles_with_mmcr2_test.c

## Purpose
Tests EBB cycles behavior while programming expected MMCR2 freeze/control bits.

## Important APIs/Data Structures
Defines expected MMCR2 values `MMCR2_EXPECTED_1` and `MMCR2_EXPECTED_2`, `cycles_with_mmcr2()`, and `main()`.

## Control Flow
The test configures an EBB cycles event, manipulates or observes MMCR2 control state, drives EBB delivery, and verifies MMCR2 values match expected masks before/after event operation.

## Dependencies
Includes `ebb.h`, stdbool, stdio, and stdlib; relies on PMU SPR access helpers from shared EBB/lib code.

## Integration Points
Part of EBB register-state validation, extending basic cycles testing to MMCR2 behavior.

## Risks
MMCR2 bit definitions and availability are CPU-specific. Incorrect expected masks can cause false failures on different PowerPC PMU generations.

## Test/Build Signals
Pass means MMCR2 state transitions match the expected values while EBB cycles events execute.
