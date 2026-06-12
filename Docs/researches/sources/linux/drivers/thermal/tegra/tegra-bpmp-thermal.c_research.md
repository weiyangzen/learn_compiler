# Research: sources/linux/drivers/thermal/tegra/tegra-bpmp-thermal.c

## Purpose
This file implements the Tegra BPMP thermal sensor driver for SoCs where thermal readings and host trip notifications are mediated by the BPMP firmware, such as Tegra186.

## Important APIs and Data Structures
`struct tegra_bpmp_thermal` stores the parent BPMP handle, device pointer, number of registered zones, and zone array. `struct tegra_bpmp_thermal_zone` stores the firmware zone index, thermal-zone device, backpointer, and work item. Thermal-zone ops are split between `tegra_bpmp_of_thermal_ops` with `.get_temp` and `.set_trips`, and `tegra_bpmp_of_thermal_ops_notrips` with only `.get_temp`.

## Control Flow
Probe queries BPMP for `CMD_THERMAL_SET_TRIP` ABI support, asks BPMP for the number of zones, allocates a zone table, probes each firmware zone by attempting a temperature read, registers a thermal zone for readable or temporarily `-EAGAIN` zones, and finally registers an MRQ handler for BPMP thermal notifications. Temperature reads send `CMD_THERMAL_GET_TEMP`. Trip programming sends `CMD_THERMAL_SET_TRIP`. BPMP host-trip MRQs locate the corresponding zone and schedule work that calls `thermal_zone_device_update()`.

## Dependencies
The driver depends on the Tegra BPMP core, `soc/tegra/bpmp-abi.h` MRQ thermal ABI structures, platform devices whose parent has BPMP drvdata, workqueues, OF thermal-zone registration, and generic thermal core update semantics.

## Integration Points
The OF compatible is `nvidia,tegra186-bpmp-thermal`. Thermal zones are registered by firmware index, so DT thermal zones must use matching sensor IDs. The BPMP MRQ handler is the interrupt-like bridge from firmware trip events into the thermal core.

## Risks
Firmware ABI differences are handled only through a query for trip support; other unexpected BPMP return codes become `-EINVAL`. Zones that fail initial reads for reasons other than `-EAGAIN` are skipped, which can mask firmware/DT mismatches. Remove frees the MRQ handler but does not explicitly flush each scheduled zone work item, so lifetime assumptions rely on devm thermal-zone teardown and platform removal ordering.

## Test and Build Signals
Build requires `CONFIG_TEGRA_BPMP_THERMAL` and Tegra BPMP headers. Runtime signals include successful zone-count query, registered thermal zones for firmware-readable sensors, temperature reads returning BPMP-provided millicelsius values, `set_trips` traffic when supported, and thermal-zone updates after `CMD_THERMAL_HOST_TRIP_REACHED` MRQs.
