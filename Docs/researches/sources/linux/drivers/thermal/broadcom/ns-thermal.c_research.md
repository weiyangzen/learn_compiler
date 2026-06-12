# Research: sources/linux/drivers/thermal/broadcom/ns-thermal.c

## Purpose
This Northstar thermal driver reads the DMU PVTMON temperature status register and exposes it as a single thermal-of zone.

## Important APIs/Data Structures
The driver keeps only the mapped PVTMON base pointer as thermal-zone private data. `ns_thermal_get_temp()` ensures the monitor is in temperature-monitor mode, reads `PVTMON_STATUS`, and applies thermal-zone slope/offset.

## Control Flow
Probe maps the first OF resource with `of_iomap()`, registers zone 0 using `devm_thermal_of_zone_register()`, and stores the mapping for remove. Remove manually unmaps with `iounmap()` because the mapping is not devm-managed.

## Dependencies
It depends on OF address translation, platform devices, MMIO accessors, and `THERMAL_OF`-style zone registration.

## Integration Points
The compatible string is `"brcm,ns-thermal"`. Temperature calibration comes from the thermal-zone slope and offset properties.

## Risks
The manual `of_iomap()`/`iounmap()` lifetime must remain balanced. Reads mutate the control register if firmware left the block in another mode. Missing slope/offset data can make raw values meaningless.

## Test/Build Signals
Build with `CONFIG_BCM_NS_THERMAL`. Runtime signals are successful OF mapping, zone registration, readable temperature, and no leaks or stale mappings across probe/remove cycles.
