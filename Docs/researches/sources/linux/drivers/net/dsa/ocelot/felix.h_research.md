# Research: sources/linux/drivers/net/dsa/ocelot/felix.h

## Purpose

This header defines the shared Felix DSA library interface and platform-description contract used by Ocelot-compatible switch front ends. It lets chip-specific drivers provide resources, register maps, VCAP properties, quirks, MDIO/PCS hooks, traffic-control hooks, phylink customization, and IRQ setup to the common `felix.c` DSA glue.

## Important APIs/Data Structures

- `ocelot_to_felix(o)`: converts embedded `struct ocelot` back to the containing `struct felix`.
- `FELIX_MAC_QUIRKS`: local quirk mask currently mapped to `OCELOT_QUIRK_PCS_PERFORMS_RATE_ADAPTATION`.
- `OCELOT_PORT_MODE_*`: bitmask constants used by chip info tables to validate device-tree `phy-mode` values.
- `struct felix_info`: platform/chip description consumed by `felix_register_switch()` and setup code. It includes MMIO resources, resource names, register fields, register maps, Ocelot ops, port modes, MAC table and VCAP limits, PTP capabilities, quirks, MDIO hooks, TC hook, scheduler speed hook, phylink MAC config hook, SerDes hook, and IRQ hook.
- `struct felix_tag_proto_ops`: per-tag-protocol setup/teardown/migration operations for NPI and `ocelot-8021q` modes.
- `struct felix`: shared driver instance containing the DSA switch pointer, `felix_info`, embedded `struct ocelot`, internal MDIO bus, PCS array, base address, selected tag protocol, transmit worker, and host flood masks.
- Exported functions: `felix_register_switch()`, `felix_port_to_netdev()`, and `felix_netdev_to_port()`.

## Control Flow

The header itself does not implement runtime control flow. Its structures define how concrete front ends enter the shared library. A front end creates a `felix_info`, then calls `felix_register_switch()`. The shared library stores the info in `struct felix`, initializes the embedded Ocelot switch, validates ports against `port_modes`, requests regmaps from either static resources or MFD-provided maps, and dispatches chip-specific behavior through `felix_info` callbacks.

Tag-protocol control is abstracted by `felix_tag_proto_ops`. The common implementation uses this contract to switch between NPI tagging and `ocelot-8021q`, migrate host forwarding and MDB state, and change conduits.

## Dependencies

The header references kernel and Ocelot switch-library types such as `struct resource`, `struct reg_field`, `struct ocelot_ops`, `struct vcap_props`, `struct ptp_clock_info`, `struct dsa_switch`, `struct mii_bus`, `struct phylink_pcs`, `struct net_device`, `enum dsa_tag_protocol`, and `enum tc_setup_type`. Most type definitions are provided by the C files before including this header.

## Integration Points

- Included by `felix.c`, `felix_vsc9959.c`, and `ocelot_ext.c`.
- `felix_info` is the primary integration contract between chip-specific drivers and the shared DSA library.
- `felix_register_switch()` is the public registration API for concrete drivers.
- `felix_port_to_netdev()` and `felix_netdev_to_port()` are exported for chip-specific Ocelot ops.
- The `pcs` array integrates internal MDIO-discovered Lynx PCS instances with phylink.

## Risks

- `resource_names` must have `TARGET_MAX` elements because the common code indexes it by target.
- `port_modes` must cover every port exposed through `num_ports`; otherwise device-tree parsing can validate against invalid memory.
- Optional callbacks are tested before use in most paths, but required fields such as `map`, `ops`, `regfields`, `vcap`, and resource names must match the chip.
- `struct felix` embeds `struct ocelot`; layout assumptions are encoded in `ocelot_to_felix()`.
- Tag protocol operations must avoid side effects that break other tagging modes, as documented in the header comments.

## Test/Build Signals

- Build validation should confirm all concrete drivers can include this header and provide complete `felix_info` initializers.
- Runtime validation should confirm `felix_register_switch()` can use both static-resource PCI style and MFD/regmap style front ends.
- Device-tree tests should exercise port mode validation against the `OCELOT_PORT_MODE_*` bitmasks.
- Tag protocol tests should cover setup, teardown, host forward masks, and conduit changes through `felix_tag_proto_ops`.
