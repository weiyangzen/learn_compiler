# Research: sources/linux/drivers/net/dsa/ocelot/seville_vsc9953.c

## Purpose
This file is the DSA platform driver for the Microchip/Microsemi Seville VSC9953 switch. It adapts the generic Felix/Ocelot switch core to the VSC9953 register layout, VCAP layout, port modes, reset sequence, internal MDIO bus, and platform probe/remove/shutdown lifecycle.

## Important APIs/Data Structures
- `vsc9953_*_regmap[]` arrays map Ocelot logical registers to VSC9953 target offsets for ANA, QS, VCAP, QSYS, REW, SYS, GCB, and DEV_GMII.
- `vsc9953_resources[]` and `vsc9953_resource_names[]` describe the memory windows consumed by Felix registration.
- `vsc9953_regfields[]` defines bitfield accessors used by the Ocelot core for reset, events, pause, port mode, and MIIM status.
- `vsc9953_vcap_*` field tables and `vsc9953_vcap_props[]` describe ES0, IS1, and IS2 key/action packing.
- `vsc9953_ops` supplies reset, watermark, and netdev/port mapping callbacks to the Ocelot core.
- `seville_info_vsc9953` is the authoritative `felix_info` instance for this switch family.

## Control Flow
Probe obtains the platform memory resource and calls `felix_register_switch()` with `DSA_TAG_PROTO_SEVILLE` and `seville_info_vsc9953`. During Felix setup, `vsc9953_reset()` soft-resets the switch core through GCB, initializes SYS SRAM, and enables the core. `vsc9953_mdio_bus_alloc()` creates the internal MSCC MIIM bus, registers it, and creates Lynx PCS instances for non-internal active ports. Remove unregisters the DSA switch, and shutdown calls `dsa_switch_shutdown()` and clears driver data.

## Dependencies
- Generic Felix and Ocelot switch infrastructure from `felix.h`, `<soc/mscc/ocelot*.h>`, and `<linux/dsa/ocelot.h>`.
- MSCC MIIM helpers from `<linux/mdio/mdio-mscc-miim.h>`.
- Lynx PCS helpers from `<linux/pcs-lynx.h>`.
- Platform device, OF matching, regfield, resource, polling, and DSA kernel APIs.

## Integration Points
- Device tree compatible `mscc,vsc9953-switch` binds this driver.
- The Felix core consumes `felix_info` to register the DSA switch and dispatch Ocelot operations.
- Internal PCS devices are exposed through the internal MDIO bus for phylink.
- VCAP metadata integrates with Ocelot ACL, VLAN, and classification programming.

## Risks
- Register offset tables are dense and hardware-specific; a wrong offset can corrupt unrelated switch blocks.
- VCAP field widths and action widths must match hardware packing or ACL/filter rules will silently misprogram entries.
- Reset and SRAM polling timeouts are fixed; boards with unusual timing may fail early.
- PCS allocation skips failures per port, so link problems may surface later as missing PCS support rather than probe failure.

## Test/Build Signals
- Build signal: enabled by the DSA Ocelot/Felix driver stack and compiled as a platform driver using `module_platform_driver()`.
- Probe signal: a platform device with the matching compatible should register a DSA switch with 10 ports.
- Runtime signal: logs should show discovered PCS devices on the internal MDIO bus for active serdes ports.
- Functional signal: Seville-tagged traffic, port link setup, VLAN/bridge operations, and Ocelot statistics/VCAP paths exercise this file.
