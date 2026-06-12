# Research: sources/linux/drivers/soc/atmel/soc.c

## Purpose
Detects Atmel/Microchip AT91-family SoCs from CIDR/EXID registers and registers a generic SoC bus device with family, SoC ID, and revision.

## Important APIs/data structures
The static `socs[]` table is built from many `AT91_SOC()` entries gated by SoC Kconfig symbols. Helpers read CIDR/EXID from legacy DBGU registers or newer chipid nodes. `at91_soc_init()` is exported within the file/header contract for initializing from a supplied table.

## Control flow
At `subsys_initcall`, the driver checks the root compatible against an allowed list, then calls `at91_soc_init()`. That function tries DBGU first, falls back to chipid, scans the SoC table for a CIDR mask match and optional EXID match, allocates attributes, computes revision from CIDR version bits, registers the SoC device, and logs detected family/SoC.

## Dependencies
Depends on OF, MMIO mapping, allocation helpers, generic SoC bus, and compile-time SoC config symbols controlling table contents.

## Integration points
Publishes AT91 identity through the SoC bus for userspace and other kernel consumers. It uses root-compatible gating to avoid probing unrelated systems.

## Risks
Correct detection depends on the compile-time table containing the target SoC; disabled family symbols remove entries. Some SAM9X7 table entries appear to pass EXID constants in the CIDR mask field, so this area is sensitive to table correctness. If no identification node is present, the driver only warns and returns no SoC device.

## Test/build signals
Build follows `CONFIG_AT91_SOC_ID` and family symbols. Runtime validation includes boot logs, `/sys/devices/soc0` attributes, and detection across DBGU-based legacy chips and chipid-based newer chips.
