# Research: sources/linux/drivers/thermal/hisi_thermal.c

## Purpose
This driver exposes HiSilicon temperature sensors for Hi6220 and Hi3660-family hardware. It programs threshold interrupts and registers the selected sensor as a thermal-of zone.

## Important APIs/Data Structures
`struct hisi_thermal_ops` abstracts SoC-specific get/enable/disable/IRQ/probe behavior. `struct hisi_thermal_data` stores registers, clock, platform device, and sensor array. `struct hisi_thermal_sensor` stores zone pointer, sensor id, IRQ name, and passive threshold.

## Control Flow
Probe maps registers, selects the SoC ops from OF match data, runs the SoC-specific probe to allocate sensors, registers each sensor as a thermal-of zone by sensor id, finds the first passive trip for the interrupt threshold, requests the IRQ, enables hardware alarms, and enables the thermal zone. The threaded IRQ clears the hardware alarm, reads temperature, logs alarm or recovery, and updates the zone when above threshold. Suspend disables sensors; resume re-enables them.

## Dependencies
The file depends on platform MMIO, OF matching, interrupts, thermal-of registration, optional clock control for Hi6220, and low-level register access.

## Integration Points
Compatible strings `"hisilicon,tsensor"` and `"hisilicon,hi3660-tsensor"` select different register layouts and conversion formulas. Passive thermal trips provide the threshold used for hardware alarms.

## Risks
Only one sensor is configured for each supported family despite multi-sensor register definitions. Missing passive trips leave `thres_temp` at zero, which can make alarm behavior wrong. The same platform IRQ index is used inside the sensor loop.

## Test/Build Signals
Build with OF, interrupts, and thermal framework support. Runtime signals include successful zone registration for the expected sensor id, IRQ request under the configured IRQ name, threshold alarm logs, and correct suspend/resume reprogramming.
