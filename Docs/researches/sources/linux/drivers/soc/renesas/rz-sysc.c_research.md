# Research: sources/linux/drivers/soc/renesas/rz-sysc.c

## Purpose
Implements the shared Renesas RZ system-controller platform driver. It registers SoC identity from SYS/SYSC registers and publishes the controller as a syscon regmap with SoC-specific access permissions.

## Important APIs/Data Structures
- `struct rz_sysc` stores MMIO base and device pointer.
- `rz_sysc_soc_init()` performs SoC ID extraction, validation, printing, and soc-device registration.
- `rz_sysc_match[]` maps RZ/G3S, RZ/G3L, RZ/G3E, RZ/V2N, and RZ/V2H compatibles to data exported by leaf files.
- `rz_sysc_probe()` maps MMIO, initializes identity, configures a 32-bit regmap, and registers it as syscon.

## Control Flow
On probe, the driver finds OF match data, maps the MMIO resource, calls `rz_sysc_soc_init()`, then builds a dynamic `regmap_config` using the matched max register and readable/writeable callbacks. The SoC ID helper derives the textual soc ID from the compatible string, reads the DEVID register, extracts revision and specific ID, rejects mismatches when an expected ID is supplied, invokes an optional SoC-specific print callback, and registers the soc device. The driver is registered at `subsys_initcall`.

## Dependencies
Depends on platform devices, OF matching, MMIO resources, regmap MMIO, `of_syscon_register_regmap()`, soc bus, cleanup helpers, and the data contracts in `rz-sysc.h`.

## Integration Points
- Compatible strings are `renesas,r9a08g045-sysc`, `renesas,r9a08g046-sysc`, `renesas,r9a09g047-sys`, `renesas,r9a09g056-sys`, and `renesas,r9a09g057-sys` when the corresponding configs are enabled.
- Downstream drivers use the registered syscon regmap.
- Userspace sees SoC identity through the soc bus.

## Risks
The compatible-string parsing assumes a comma and hyphen format; unusual compatible names could produce bad `soc_id`. `soc_device_register()` is not paired with an unregister path in this file. Access-control callbacks are SoC data; wrong callbacks can either block clients or permit dangerous writes.

## Test/Build Signals
Build with `CONFIG_SYSC_RZ` plus at least one SoC data config. Runtime success is a detected Renesas SoC log, no mismatch warning, syscon registration success, and working regmap clients.
