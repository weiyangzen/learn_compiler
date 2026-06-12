# Research: sources/linux/drivers/net/ethernet/freescale/dpaa2/dpaa2-switch.c

## Purpose
`dpaa2-switch.c` is the main DPAA2 Ethernet switch driver for Management Complex `dpsw` objects. It probes a DPSW, creates one Linux `net_device` per switch port, exposes switchdev/bridge/VLAN/FDB/TC offload hooks, manages the shared control interface for CPU traffic, connects optional DPMAC/PHY endpoints, and handles runtime link and endpoint interrupts.

## Important APIs and Data Structures
- Registers an `fsl_mc_driver` for object type `dpsw` and three notifier blocks: netdevice upper-change events, switchdev events, and switchdev blocking events.
- `dpaa2_switch_port_ops` implements `.ndo_open`, `.ndo_stop`, stats, MTU, FDB dump, VLAN RX filter add/remove, TX, parent ID, physical port name, and TC setup.
- Core state is carried by `struct ethsw_core` and per-port state by `struct ethsw_port_priv` from `dpaa2-switch.h`.
- Per-port forwarding domains are modeled with `struct dpaa2_switch_fdb`; TC/ACL/mirror ownership is modeled with `struct dpaa2_switch_filter_block`.
- The shared CPU datapath uses two `struct dpaa2_switch_fq` instances: one RX queue and one TX error/confirmation queue.
- Most hardware operations are MC commands from `dpsw.h` plus DPBP buffer-pool commands, DPIO enqueue/pull/release/rearm APIs, and DPAA2 FD helpers.

## Control Flow
- Probe path: `dpaa2_switch_probe()` allocates `ethsw_core`, gets an MC portal, calls `dpaa2_switch_init()`, allocates port/FDB/filter arrays, probes each port, attaches NAPI to the first netdev, sets up IRQs, then registers all port netdevices.
- Switch initialization opens the DPSW, validates API version and attributes, resets the object, strips default VLAN 1 membership, allocates an ordered workqueue, removes default FDB 0, and brings up the control interface.
- Port initialization gets TX queue destination ID, creates a private FDB, installs default VLAN 1 as PVID/untagged, sets flooding, creates and binds an ACL table, and traps STP group MAC traffic to the control interface.
- Open/stop toggles the hardware interface, starts/stops MAC phylink when present, and reference-counts shared NAPI enablement with `ethsw->napi_users`.
- TX path linearizes/unshares SKBs, reserves DPAA2 annotation headroom, maps one buffer as a single FD, enqueues through `dpaa2_io_service_enqueue_qd()`, and frees on TX confirmation.
- RX path consumes FDs from DPIO stores, builds SKBs from page buffers, strips PVID VLAN tags, sets `offload_fwd_mark` for bridged ports, and reinjects packets with `netif_receive_skb()`.
- Switchdev paths handle bridge join/leave, STP state, learning, flooding, VLAN and MDB objects, and asynchronous FDB add/delete work items under RTNL.
- TC setup binds/unbinds clsact ingress flow blocks to per-port ACL tables and forwards flower/matchall requests to sibling classifier/mirror implementation files.

## Dependencies
- Local headers: `dpaa2-switch.h`, with external local dependencies on `dpaa2-mac.h` and `dpsw.h`.
- Kernel networking subsystems: netdevice, rtnetlink, bridge, VLAN, switchdev, TC flower/matchall, notifier chains, NAPI, SKB, and DMA mapping.
- DPAA2 services: FSL MC bus/device APIs, DPIO service queues/stores/notifications, DPBP buffer pools, DPAA2 frame descriptors, IOMMU address translation, and DPMAC endpoint handling via `dpaa2_mac_*`.

## Integration Points
- Integrates with Linux bridge by rejecting VLAN-unaware bridges, moving ports between FDB domains on bridge join/leave, preserving VLAN RX filters, and offloading bridge-port state.
- Integrates with switchdev for FDB, MDB, VLAN, STP, learning, and flood flags; unsupported attributes return `-EOPNOTSUPP` or validation errors.
- Integrates with TC clsact ingress offload through shared `flow_block_cb` instances and driver-wide `dpaa2_switch_block_cb_list`.
- Integrates with MC IRQ delivery for link and endpoint change events; endpoint events connect or disconnect DPMAC-backed MAC/PHY state.
- Integrates with the control interface as a CPU port added to flooding domains and used for trapped/redirected traffic.

## Risks
- The driver relies on strict DPSW firmware capabilities: control interface enabled, per-FDB flooding/broadcast domains, enough FDBs, and API version at least 8.9.
- FDB reassignment on bridge join/leave assumes RTNL protection and correct cleanup of old flood domains; missed updates could leak traffic between standalone and bridged domains.
- RX assumes received control-interface frames are single-buffer FDs and have a VLAN header; invalid formats or unexpected VLAN state are dropped.
- Buffer accounting and DMA/IOMMU translation are sensitive: mismatched map/unmap directions or failed refill can cause packet loss or memory leaks.
- `dpaa2_switch_port_vlans_add()` repeats the same attributes/space check twice, which is likely harmless but indicates a maintenance hazard.
- Error paths during per-port initialization create hardware FDB/ACL/VLAN state before all later steps succeed; unwind is mostly handled at higher remove/teardown layers, so partial probe failures need hardware reset coverage.

## Test/Build Signals
- Builds only in a Linux kernel tree with DPAA2/FSL MC, DPSW, DPBP, DPIO, switchdev, bridge VLAN filtering, and TC offload support available.
- Useful compile signals include unresolved `dpsw_*`, `dpbp_*`, `dpaa2_io_*`, `dpaa2_mac_*`, and classifier symbols declared in `dpaa2-switch.h`.
- Runtime smoke tests should cover DPSW probe/remove, per-port `ip link set up/down`, bridge join/leave with VLAN filtering, VLAN add/delete, FDB/MDB add/delete, MTU changes, link endpoint IRQs, and CPU-directed RX/TX confirmation.
- Hardware/firmware tests should verify unsupported DPSW attributes fail probe cleanly and that buffer-pool refill/drain does not leak pages across repeated interface cycles.
