# Research: sources/linux/tools/testing/selftests/powerpc/pmu/ebb/back_to_back_ebbs_test.c

## Purpose
Verifies that back-to-back EBB events can be delivered and handled repeatedly without losing state.

## Important APIs/Data Structures
Defines `NUMBER_OF_EBBS`, `ebb_callee()`, `back_to_back_ebbs()`, and `main()` using shared EBB helpers.

## Control Flow
The test sets up an EBB event and handler, drives a workload until the handler has run the configured number of times, then checks counters and EBB state for spurious or missing events.

## Dependencies
Includes `ebb.h`, stdio/stdlib/stdbool, and links with EBB support/handler assembly.

## Integration Points
Part of the EBB PMU sub-suite and reuses the common `ebb_state` accounting.

## Risks
Event timing and sample periods must create close EBB delivery without saturating or starving the handler. Hardware differences can alter interrupt spacing.

## Test/Build Signals
Pass means at least the configured EBB count was handled with acceptable EBB state and no unexpected counter anomalies.
