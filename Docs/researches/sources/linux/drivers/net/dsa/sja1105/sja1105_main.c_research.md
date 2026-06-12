# Research: sources/linux/drivers/net/dsa/sja1105/sja1105_main.c

## Purpose

This file is the main DSA/SPI driver for NXP SJA1105 and SJA1110 Ethernet switches. It owns device probing, static configuration construction and reload, DSA switch operations, bridge/FDB/VLAN behavior, phylink callbacks, management transmit, tc offloads, and subsystem setup/teardown.

## Important APIs/Data Structures

- `struct sja1105_private` is the driver-private state used throughout the file for SPI device access, chip info, DSA switch pointer, static configuration tables, locks, PTP data, flow rules, CBS state, PCS pointers, and port settings.
- `sja1105_switch_ops` exposes the driver to DSA: setup/teardown, FDB/MDB, VLAN, bridge flags, STP, phylink, ethtool, timestamping, tc, mirroring, policing, devlink, tag_8021q, and upper-device checks.
- `sja1105_phylink_mac_ops` supplies PCS selection and link-up/link-down handling.
- Static table initialization helpers build MAC, xMII, FDB, VLAN, L2 lookup, L2 forwarding, policing, general, AVB, and SJA1110 PCP-remapping tables before upload.
- `sja1105_static_config_reload()` performs coordinated switch reset/re-upload for settings that cannot be dynamically changed.

## Control Flow

- Probe resets optional GPIO, allocates private and DSA structures, configures SPI limits, identifies the chip, initializes locks, parses port DT data, allocates CBS state when enabled, and registers the DSA switch.
- DSA setup optionally disables the SJA1110 microcontroller, builds and uploads static config, configures clocking, initializes TAS and tc-flower state, registers PTP and MDIO/PCS buses, sets up devlink, registers tag_8021q, and advertises switch capabilities.
- Static configuration load frees old config, initializes table metadata, populates all required tables, and uploads the packed config over SPI.
- Runtime operations prefer dynamic table writes for MAC config, L2 forwarding, FDB, VLAN, mirroring, CBS, and management routes. Operations such as VLAN Ethertype changes, ageing time, MTU policing changes, best-effort policing, virtual links, and scheduling use full static reload.
- Static reload locks FDB and management transmit, freezes PTP operations, snapshots PHC time, uploads the new static config, restores PHC time with elapsed reset compensation, replays phylink state, reconfigures clocking, and reloads CBS shapers.
- Remove and shutdown unregister or shut down the DSA switch; teardown reverses tag_8021q, devlink, MDIO, PTP, flower, TAS, and static-config setup.

## Dependencies

- Includes Linux SPI, GPIO, phylink, OF, networking, bridge, DSA 802.1Q, and units headers.
- Includes `sja1105.h` for the driver-wide data model and `sja1105_tas.h` for time-aware scheduling hooks.
- Calls helpers implemented in the listed sibling files: dynamic config, SPI upload/transfer, ethtool stats, flower offload, MDIO/PCS registration, and PTP timestamping.
- Relies on chip descriptors from `sja1105_spi.c` for register addresses, feature flags, table ops, dynamic ops, reset commands, FDB commands, PTP callbacks, clocking hooks, and supported interface modes.

## Integration Points

- DSA core invokes `sja1105_switch_ops` callbacks for bridge, VLAN, FDB, tc, ethtool, timestamping, MTU, and tag protocol operations.
- Phylink invokes MAC callbacks, and link-up reprograms MAC speed plus RGMII clocking through dynamic config and clocking helpers.
- The tagger receives deferred management transmit and SJA1110 metadata timestamp handlers through `sja1105_connect_tag_protocol()`.
- PTP integration is two-way: main reload code preserves PHC time across resets, while PTP code uses dynamic AVB writes and management-route timestamps.
- tag_8021q integration supplies isolation VLANs and bridge VLAN IDs used when user operations pass VID zero.

## Risks

- Static reload is a high-blast-radius path: it resets the switch, replays time, replays links, and must preserve software-maintained dynamic state such as FDB and CBS entries.
- FDB handling differs significantly between E/T hash bins and P/Q/R/S/SJA1110 searchable TCAM behavior; wrong chip info or search behavior can evict or duplicate entries.
- Bridge/VLAN/tag_8021q state shares the same hardware VLAN table; reserved DSA VLAN ranges and one-VLAN-aware-bridge limitations are enforced to avoid corrupting isolation.
- Management transmit requires sleepable SPI setup in deferred work; timestamp clone lifetime and `mgmt_lock` ordering must be maintained.
- Many callbacks update static table memory before applying hardware changes, so error paths may leave software state ahead of hardware state unless carefully handled.

## Test/Build Signals

- Build signal: the SPI driver table, OF match table, DSA ops, phylink ops, and all cross-file helper declarations must resolve.
- Probe signal: logs should show successful chip identification, static config upload, PTP clock registration, MDIO registration when applicable, and DSA switch registration.
- Runtime signal: bridge join/leave, STP transitions, VLAN add/delete, FDB add/delete/dump, `tc` CBS/flower, mirror, policer, MTU, and ageing-time commands should complete without static reload failures.
- Hardware signal: after static reloads, link state should be replayed, PHC time should remain monotonic apart from expected adjustment precision, and CBS/FDB state should persist.
