# Research: sources/linux/drivers/bus/omap-ocp2scp.c

## Purpose

This file is a small TI glue driver for OMAP/AM OCP2SCP bus bridges. Its job is to populate child devices beneath the bridge and, on most compatible SoCs, patch the `OCP2SCP_TIMING` register so the `SYNC2` field uses a safe reset value for read transactions.

## Important APIs/Data Structures

- `omap_ocp2scp_probe()` is the main entry point and contains all functional behavior.
- `OCP2SCP_TIMING` and `SYNC2_MASK` define the only register this driver touches.
- The `omap_ocp2scp_id_table` of compatible strings distinguishes the common path from the `ti,am437x-ocp2scp` variant that skips the timing write workaround.

## Control Flow

- Probe first populates DT child devices with `of_platform_populate()` when an OF node exists.
- It then enables runtime PM for the bridge device.
- For all compatibles except `ti,am437x-ocp2scp`, the driver maps the first memory resource, takes a runtime PM reference with `pm_runtime_get_sync()`, reads `OCP2SCP_TIMING`, forces the low nibble to `0x6`, writes it back, and drops the PM reference.
- Remove simply disables runtime PM and depopulates child devices.

## Dependencies

- Runtime PM APIs from `<linux/pm_runtime.h>`.
- OF child-device population through `<linux/of_platform.h>`.
- Resource mapping through `platform_get_resource()` and `devm_ioremap_resource()`.

## Integration Points

- Child platform devices under the OCP2SCP node depend on this driver to be populated.
- The register workaround directly affects downstream peripherals that use the OCP-to-SCP bridge for reads.
- DT compatibility decides whether the bridge is purely a bus-population node or a bus-population node plus timing-fixup hook.

## Risks

- The probe sequence populates child devices before validating later PM/MMIO steps, so a late failure could leave partially initialized child enumeration until driver teardown.
- The AM437x exemption is compatibility-string based; a binding error would either skip a needed fixup or apply one where the hardware does not expect it.
- The file does not check the return value from `pm_runtime_get_sync()`, so PM failures can be hidden behind subsequent MMIO access attempts.

## Test/Build Signals

- Build signal: module registration is through `module_platform_driver(omap_ocp2scp_driver)`.
- Runtime signal: successful probe should populate OF children and, on non-AM437x systems, rewrite the `SYNC2` timing field.
- Failure signal: probe logs either child-population failures or MMIO mapping errors; remove has no special cleanup beyond depopulation and PM disable.
