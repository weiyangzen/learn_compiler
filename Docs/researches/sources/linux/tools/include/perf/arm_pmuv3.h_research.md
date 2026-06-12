# Research: sources/linux/tools/include/perf/arm_pmuv3.h

## Purpose

`arm_pmuv3.h` defines ARM PMUv3 and related event selector constants for Linux tools.

## Important APIs and Data Structures

The API surface is a set of `ARMV8_PMUV3_PERFCTR_*`, `ARMV8_SPE_PERFCTR_*`, and `ARMV8_AMU_PERFCTR_*` macros mapping named architectural events to numeric event codes.

## Control Flow

There is no runtime flow. Tools include this header and use the constants when encoding or decoding PMU event requests.

## Dependencies

The file is self-contained and relies on consumers to include the appropriate perf or PMU infrastructure headers around it.

## Integration Points

Perf tooling and tests use these constants to map human-readable ARM event names to raw PMU event numbers.

## Risks

Event-code drift against ARM architecture specifications or kernel PMU support can mislabel counters. Adding new events requires avoiding collisions with existing architectural, SPE, and AMU ranges.

## Test and Build Signals

Signals include perf tool builds on ARM-aware configurations, event table tests, and runtime perf stat/list checks on systems exposing ARM PMUv3 events.
