# Research: sources/linux/drivers/net/dsa/ocelot/ocelot_ext.c

## Purpose

This file is the platform-driver front end for external Ocelot switches, specifically the MFD/SPI-controlled `mscc,vsc7512-switch` compatible. It supplies Ocelot/VSC7514-family register metadata and callbacks through a `felix_info` instance, then delegates switch registration and DSA behavior to the shared Felix library.

## Important APIs/Data Structures

- `VSC7514_NUM_PORTS`: declares 11 switch ports for this front end.
- `vsc7512_port_modes[]`: supported interface-mode bitmasks per port, with internal modes on ports 0-3, SerDes modes on several ports, and SGMII-only on port 9.
- `ocelot_ext_ops`: `struct ocelot_ops` using generic Ocelot reset/watermark helpers plus Felix netdev/port mapping helpers.
- `vsc7512_resource_names[]`: target-to-regmap names expected from the parent MFD device.
- `vsc7512_info`: chip descriptor passed to `felix_register_switch()`, using `vsc7514_regfields`, `vsc7514_regmap`, `vsc7514_vcap_props`, generic Ocelot phylink MAC config, and Ocelot SerDes configuration.
- `ocelot_ext_switch_driver`: platform driver with probe/remove/shutdown callbacks and OF match table.

## Control Flow

On platform probe, `ocelot_ext_probe()` calls `felix_register_switch()` with switch base zero, one flooding PGID, PTP disabled, MAC Merge disabled, initial `DSA_TAG_PROTO_OCELOT`, and `vsc7512_info`. Because `vsc7512_info.resources` is not set, the shared Felix code obtains regmaps from the parent MFD device using `vsc7512_resource_names`.

Remove gets the stored `struct felix` from device driver data and unregisters the DSA switch. Shutdown calls `dsa_switch_shutdown()` and clears driver data. Module registration is through `module_platform_driver()`.

## Dependencies

This file depends on the Ocelot MFD/regmap provider, platform-device infrastructure, generic Ocelot helpers, VSC7514 register metadata, DSA tag protocol support selected by Kconfig, and the shared `felix.h` registration API.

## Integration Points

- Device-tree match: `mscc,vsc7512-switch`.
- Parent MFD regmaps are referenced by names such as `sys`, `rew`, `s0`, `s1`, `s2`, `qs`, `qsys`, and `ana`.
- Shared Felix library handles DSA registration, setup, port parsing, regmap lookup, tag protocol, and all switch callbacks.
- Generic Ocelot code supplies reset, watermark handling, phylink MAC config, and SerDes configuration.
- The module imports namespace `MFD_OCELOT`.

## Risks

- Probe depends on the parent MFD having already registered all named regmaps. Missing names surface later during common Felix setup.
- The port-mode table must match the VSC7512/VSC7514 hardware and device-tree port definitions.
- PTP and MAC Merge are passed as disabled; users expecting those features through this front end will not get them from this file.
- There is no local MDIO/PCS setup hook; link support depends on generic Ocelot SerDes configuration and external PHY description.

## Test/Build Signals

- Build requires `NET_DSA_MSCC_OCELOT_EXT`, `MFD_OCELOT`, `MSCC_OCELOT_SWITCH_LIB`, and the shared Felix library.
- Probe tests should use an MFD parent exposing the expected regmap names and a valid `ports` or `ethernet-ports` node.
- Runtime tests should verify DSA switch registration, SerDes setup through `ocelot_port_configure_serdes()`, VLAN/bridge/FDB behavior inherited from `felix.c`, and clean remove/shutdown.
