# Research: sources/linux/drivers/thermal/intel/intel_bxt_pmic_thermal.c

## Purpose
This platform driver connects Broxton Whiskey Cove PMIC thermal interrupt registers to Linux thermal-zone updates. It does not create thermal zones itself; it maps PMIC interrupt bits to pre-existing thermal zone names and triggers updates.

## Important APIs/Data Structures
`struct trip_config_map` describes PMIC IRQ, mask, event-status, and trip number fields. `struct thermal_irq_map` maps a sensor handle such as `STR0` to one or more trip configs. `struct pmic_thermal_data` packages the map table. The driver uses PMIC regmap and regmap IRQ translation.

## Control Flow
Probe gets the parent `intel_soc_pmic`, resolves virtual IRQs from platform IRQ resources, requests threaded IRQs, and unmasks configured thermal interrupt bits. The IRQ handler walks all sensor/trip mappings, reads interrupt status, checks matching bits, reads event status, looks up the thermal zone by name, calls `thermal_zone_device_update()`, and clears the IRQ bit.

## Dependencies
The driver depends on the Intel SoC PMIC MFD parent, regmap IRQ infrastructure, platform device IDs, and thermal zones named by firmware/other PMIC thermal components.

## Integration Points
It binds to platform ID `bxt_wcove_thermal`. The thermal core integration is by name lookup (`STR0` through `STR3`) and update notification, not by direct zone registration.

## Risks
If named zones are absent, interrupts are still acknowledged but no zone updates occur. The handler returns handled on regmap read failures, which avoids IRQ storms but can hide hardware access issues. Some mapping fields such as `trip_num` are not consumed by current logic.

## Test/Build Signals
Runtime signals include successful IRQ requests for PMIC IRQ resources, unmasked PMIC thermal interrupts, and thermal zone updates when PMIC status bits fire. Build requires the PMIC MFD and regmap interfaces.
