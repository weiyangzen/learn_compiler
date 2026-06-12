# Research: sources/linux/include/uapi/linux/coresight-stm.h

## Purpose
This header exposes CoreSight System Trace Macrocell flags and option constants for userspace trace transactions.

## Important APIs/Data Structures
The key flags are `STM_FLAG_TIMESTAMPED`, `STM_FLAG_MARKED`, and `STM_FLAG_GUARANTEED`, built with `_BITUL`. Options are `STM_OPTION_GUARANTEED` and `STM_OPTION_INVARIANT`.

## Control Flow
There is no executable flow. Userspace or kernel interfaces use the flags to request timestamped, marked, or guaranteed trace behavior, and use the option enum to select guaranteed versus invariant timing semantics.

## Dependencies
The header depends on `linux/const.h` for typed bit macros.

## Integration Points
It integrates CoreSight STM device interfaces, trace producers, and tooling that configures STM transaction properties.

## Risks
Guaranteed transactions may stall the bus or system to ensure trace acceptance. Invariant timing does not guarantee capture, so consumers must not confuse timing invariance with data reliability.

## Test/Build Signals
Build signals are inclusion by STM tooling. Runtime signals include trace packets carrying expected timestamp/mark metadata and option-specific behavior on hardware supporting guaranteed or invariant transactions.
