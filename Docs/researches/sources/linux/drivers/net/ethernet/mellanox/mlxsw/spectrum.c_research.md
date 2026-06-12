# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/spectrum.c

## Purpose

`spectrum.c` is the main Mellanox Spectrum Ethernet switch driver implementation. It binds Spectrum ASIC generations to the mlxsw core, wires generation-specific operation tables, creates netdevices for front-panel and CPU ports, initializes switching/routing/ACL/NVE/PTP/resource subsystems, handles traps and events, and translates Linux netdevice topology changes into hardware state.

## Important APIs/Data Structures

- Generation entry points `mlxsw_sp1_init()`, `mlxsw_sp2_init()`, `mlxsw_sp3_init()`, and `mlxsw_sp4_init()` populate `struct mlxsw_sp` operation pointers before calling shared `mlxsw_sp_init()`.
- `mlxsw_sp_init()` / `mlxsw_sp_fini()` are the central lifecycle functions, sequencing KVDL, PGT, LAG, FID, policers, traps, buffers, SPAN, switchdev, counters, AFA, IPv6 KVDL cache, NVE, port ranges, ACL, router, PTP, notifier, dpipe, module info, sampling hash table, and ports.
- `struct mlxsw_driver` instances and PCI driver tables register Spectrum 1-4 with mlxsw core and PCI.
- `mlxsw_sp_port_netdev_ops` provides netdevice callbacks for open, stop, transmit, MAC address, MTU, VLAN, TC, feature, stats, and hardware timestamp handling.
- `struct mlxsw_sp_lag` stores LAG device association, ID, and refcount. Port mapping events use `struct mlxsw_sp_port_mapping_event`.
- Sampling and IPv6 KVDL sharing use rhashtables: `mlxsw_sp_sample_trigger_node` and `mlxsw_sp_ipv6_addr_node`.

## Control Flow

Module init registers four mlxsw core drivers, then four PCI drivers; exit unregisters them in reverse. A generation init function installs the correct ops tables and invokes `mlxsw_sp_init()`. Shared init performs a long ordered subsystem bring-up and uses reverse-order labels for cleanup on failure. Port creation first reads module mapping, sets SWID and core port metadata, allocates a netdevice and per-CPU stats, configures speed, MTU, buffers, ETS/DCB, FIDs, qdiscs, VLAN filtering, NVE, default PVID/VLAN, PTP shaper work, overheat state, and finally registers the netdevice. Removal cancels delayed work, unregisters the netdevice, flushes VLAN/FID/NVE/qdisc/DCB/buffer state, and unmaps the module.

Packet transmit checks core queue availability, pads the skb, applies special PTP-as-data handling when needed, transmits via `mlxsw_core_skb_transmit()`, and updates per-CPU stats or drops. Receive trap listeners map local ports to netdevices, update stats, set protocol, and feed NAPI GRO, optionally setting bridge/router offload marks.

Netdevice notifier flow starts at `mlxsw_sp_netdevice_event()`, respins SPAN, and dispatches by device kind. Port, LAG, VLAN, bridge, macvlan, and VxLAN handlers validate topology in `NETDEV_PRECHANGEUPPER`, perform joins/leaves on `NETDEV_CHANGEUPPER`, replay upper/lower enslaving when needed, and reflect LAG lower-state changes into collector/distributor hardware state.

## Dependencies

The file depends heavily on kernel networking, devlink, notifier, bridge, VLAN, LAG, VxLAN, PTP, rhashtable, and PCI APIs. Internal dependencies include `spectrum.h`, `pci.h`, `core.h`, `core_env.h`, `reg.h`, `port.h`, `trap.h`, `txheader.h`, `spectrum_cnt.h`, `spectrum_dpipe.h`, `spectrum_acl_flex_actions.h`, `spectrum_span.h`, `spectrum_ptp.h`, and `spectrum_trap.h`. Hardware programming is done primarily through packed register payloads and `mlxsw_reg_write()` / `mlxsw_reg_query()`.

## Integration Points

The file is the integration hub for the generation-specific files in this work item. It selects `mlxsw_sp1_kvdl_ops` or `mlxsw_sp2_kvdl_ops`, `mlxsw_sp1_acl_tcam_ops` or `mlxsw_sp2_acl_tcam_ops`, and Spectrum-1 versus later MR TCAM, router, switchdev, FID, PTP, SPAN, policer, trap, and mall ops. It exposes helper APIs declared in `spectrum.h`, including flow counter management, VLAN/STP programming, port lookup, IPv6 KVDL sharing, parsing-depth control, and sampling trigger management.

## Risks

- Initialization ordering is critical. Comments call out dependencies such as LAG before FIDs, SPAN before router/switchdev, and ETS/buffers before DCB.
- Error unwinding must mirror successful initialization exactly; missing one cleanup can leak hardware state, registered notifiers, delayed work, or devlink resources.
- Netdevice topology validation is complex and spans bridges, LAGs, VLANs, OVS, macvlan, L3 masters, and VxLAN. Incorrect acceptance can expose unsupported hardware configurations.
- Port mapping events run asynchronously. The driver disables event generation and cancels queued work during removal to avoid use-after-free.
- Several paths depend on firmware resources being valid. Missing resources produce `-EIO` in init/resource paths.
- PTP transmit special handling mutates skb VLAN tagging and tx header mode, so timestamping regressions can affect normal packet accounting and egress behavior.

## Test/Build Signals

Build coverage should include the module against kernel networking, devlink, PCI, PTP, bridge, VLAN, and switchdev APIs. Runtime signals include successful module registration, firmware revision acceptance, devlink resource registration, clean `mlxsw_sp_init()` and `mlxsw_sp_fini()` paths, creation/removal of all expected ports, successful port split/unsplit, working LAG and bridge enslave/deslave, VxLAN bridge validation, hardware counter reads, and absence of warnings for invalid local ports, missing resources, leaked parsing-depth refs, or non-empty VLAN lists during port removal.
