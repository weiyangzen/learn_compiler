# Research: sources/linux/drivers/thermal/db8500_thermal.c

## Purpose
This driver connects ST-Ericsson DB8500 PRCMU hot-monitor interrupts to a thermal zone. It approximates temperature by interpolating between fixed threshold points managed by PRCMU firmware.

## Important APIs/Data Structures
`db8500_thermal_points[]` defines ordered interrupt thresholds. `struct db8500_thermal_zone` stores the thermal zone and current interpolated temperature. The thermal callback returns that interpolated value.

## Control Flow
Probe allocates state, requests low and high PRCMU hot-monitor IRQs, registers thermal zone 0, initializes PRCMU low/high thresholds, and starts sensing. Low/high IRQ handlers move the active threshold window, update `interpolated_temp`, and notify the thermal zone. Suspend stops PRCMU sensing; resume reinstalls the initial window.

## Dependencies
The file depends on PRCMU MFD APIs, named platform IRQs, thermal-of registration, OF matching, and interrupt handling.

## Integration Points
The compatible string is `"stericsson,db8500-thermal"`. Thermal events are driven by firmware threshold crossings rather than direct MMIO reads.

## Risks
The temperature is coarse and threshold-based, not a precise sensor reading. The threshold index logic assumes the point array remains sorted. IRQ names must match platform data or DT.

## Test/Build Signals
Build with DB8500 PRCMU headers and thermal support. Runtime signals include successful `"IRQ_HOTMON_LOW"` and `"IRQ_HOTMON_HIGH"` requests, PRCMU threshold reconfiguration on interrupts, and thermal-zone updates at each crossing.
