# Research: sources/linux/include/vdso/time.h

## Purpose
This header defines vDSO time namespace offset data.

## Important APIs/Data Structures
`struct timens_offset` stores signed seconds and nanoseconds offsets used to adjust selected clocks for time namespaces.

## Control Flow
vDSO time namespace paths read host time from the real VVAR page and add `timens_offset` values from the namespace VVAR page for affected clocks.

## Dependencies
It includes `<uapi/linux/types.h>` for signed 64-bit and long-compatible fields.

## Integration Points
It integrates with `vdso/datapage.h`, where `vdso_clock` overlays `basetime[]` with `offset[]` for namespace pages.

## Risks
Offset field sizes must match both native and compat expectations. Incorrect offset application can break namespace isolation or clock monotonicity.

## Test/Build Signals
Signals include time namespace tests for realtime/boottime offsets and unchanged behavior for clocks not affected by namespaces.
