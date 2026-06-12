# Research: sources/linux/drivers/net/dsa/ocelot/felix.c

## Purpose

This file is the shared DSA front end for Ocelot-compatible switches that use Felix-style host connectivity. It adapts Linux DSA callbacks to the Ocelot switch library, manages runtime selection between NPI and `ocelot-8021q` tagging protocols, initializes regmaps and Ocelot port structures from `struct felix_info`, integrates phylink/PCS, handles FDB/MDB/bridge/VLAN/LAG/STP/TC/devlink operations, and implements timestamping and MMIO packet injection/extraction glue.

## Important APIs/Data Structures

- `felix_switch_ops`: the central DSA operation table. It exposes tag protocol selection/change, setup/teardown, FDB/MDB/LAG/bridge/VLAN/STP, phylink, statistics, timestamping, TC flower/policer/mirror, devlink shared-buffer, MRP, DSCP/default priority, MAC Merge, HSR, host flood, and conduit callbacks.
- `felix_phylink_mac_ops`: phylink MAC operations that select PCS, apply optional chip-specific MAC config, and forward link up/down to the Ocelot library.
- `felix_tag_npi_proto_ops` and `felix_tag_8021q_proto_ops`: implementations of the `felix_tag_proto_ops` contract.
- `felix_register_switch()`: exported registration entry point used by chip front ends.
- `felix_port_to_netdev()` and `felix_netdev_to_port()`: exported helpers used by chip-specific `ocelot_ops`.
- VCAP filter programming helpers for `tag_8021q`: `felix_tag_8021q_vlan_add_rx()`, `felix_tag_8021q_vlan_add_tx()`, and deletion/update helpers.

## Control Flow

Registration starts in `felix_register_switch()`, which allocates `struct felix` and `struct dsa_switch`, embeds and initializes `struct ocelot`, stores chip info, sets DSA operation tables, and calls `dsa_register_switch()`.

DSA setup calls `felix_setup()`. It builds Ocelot structures with `felix_init_structs()`, parses the device tree port modes, requests regmaps for all Ocelot targets and per-port register blocks, initializes regfields, optionally allocates an internal MDIO bus, initializes the Ocelot core, sets up PTP if enabled, initializes each available port, configures SerDes if the front end provides a hook, installs default PCP/DEI QoS maps, requests chip-specific IRQs, registers devlink shared buffers, and selects the initial tag protocol.

Tag protocol flow is explicit. `felix_change_tag_protocol()` maps DSA tag protocols to either NPI or `ocelot-8021q` ops, runs the new protocol setup, migrates shared state such as MDBs and host flood PGIDs, updates trap destinations for no-XTR-IRQ hardware, tears down the old protocol, and records the new protocol. NPI setup requires a single CPU conduit and programs the hardware CPU/NPI port. `ocelot-8021q` setup registers the tagger, configures CPU/user port assignments, adjusts BPDU forwarding, drains the CPU extraction queue, and enables software untagging of VLAN-aware bridge PVID traffic.

Switch operation callbacks mostly translate DSA concepts to Ocelot library calls. FDB/MDB callbacks classify DSA databases into bridge devices or standalone entries and remap CPU/NPI ports where needed. Bridge, VLAN, LAG, STP, ageing, priority, policer, mirror, flower, shared-buffer, MAC Merge, and MRP operations forward to Ocelot helpers with Felix-specific adjustments.

Timestamping flow delegates configuration to Ocelot and handles the special no-extraction-IRQ workaround. RX timestamping may drop the Ethernet-notification skb, poll the MMIO extraction queue for the real trapped frame, classify PTP frames, and inject valid timestamped frames into the stack. TX timestamping records an Ocelot clone pointer so deferred MMIO injection can purge it on failure.

Teardown reverses setup: tag protocol teardown under RTNL, per-port deinit, devlink shared-buffer unregister, timestamp deinit, Ocelot deinit, and optional MDIO free.

## Dependencies

This file depends on DSA, `dsa_8021q`, Ocelot tagger data, Ocelot switch-library APIs, Ocelot VCAP/QSYS/SYS/ANA/PTP register definitions, phylink, platform/device-tree helpers, PTP packet classification, kthread work, and netdev LAG/bridge infrastructure. It depends on `felix.h` for `struct felix`, `struct felix_info`, and the exported front-end contract.

## Integration Points

- Common library object `mscc_felix_dsa_lib.o` exports `felix_register_switch()` to concrete drivers.
- Chip-specific data and hooks enter through `struct felix_info`.
- DSA taggers integrate through `dsa_tag_8021q_register()`, `ocelot_8021q_tagger_data()`, and VCAP rules.
- Ocelot library integration is pervasive through `ocelot_*` helpers for switching, stats, timestamping, TC, devlink, VLAN, FDB/MDB, and register access.
- Device tree integration parses `ports` or `ethernet-ports` nodes and validates `phy-mode`.
- Phylink integrates via optional PCS objects created by chip front ends.

## Risks

- Tag protocol switching has multi-step hardware migration; failures after partial setup depend on teardown and migration code leaving consistent state.
- `felix_update_tag_8021q_rx_rules()` assumes the ES0 rule exists; missing rules would result in dereferencing a null filter pointer.
- NPI mode does not support multiple conduits or LAG conduits; user ports must be down when changing the NPI conduit.
- The no-XTR-IRQ timestamp workaround depends on receiving Ethernet notifications and correctly draining MMIO extraction queues.
- `felix_mrp_del()` calls `ocelot_mrp_add()` in this file, which appears suspicious from local source inspection and should be checked against intended Ocelot API behavior.
- Resource-name and port-mode correctness are delegated to each `felix_info`.

## Test/Build Signals

- Build should confirm all DSA callbacks match current kernel prototypes and all exported symbols are consumed by concrete drivers.
- Probe tests should cover both resource-backed and MFD/regmap-backed front ends, valid and invalid device-tree port modes, and optional MDIO/PCS creation.
- Tag protocol tests should switch between NPI and `ocelot-8021q`, migrate MDBs and host flood, and validate conduit changes including LAG rejection in NPI mode.
- Networking tests should cover bridge/VLAN/LAG/FDB/MDB/STP/HSR behavior and CPU-port special cases.
- Timestamping tests should cover normal RX/TX timestamping and the no-XTR-IRQ path with PTP event and general messages.
