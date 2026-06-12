# Research: sources/linux/drivers/net/ethernet/mscc/ocelot.c

## Purpose
`ocelot.c` is the core Microsemi Ocelot switch-family library implementation. It programs MAC tables, VLAN tables, VCAP filters, frame injection/extraction, bridge forwarding domains, LAGs, MDBs, QoS, mirroring, phylink MAC state, port initialization, CPU-port setup, switch reset, and global switch initialization/deinitialization.

## Important APIs/data structures
Exported MAC-table APIs include `ocelot_mact_learn()`, `ocelot_mact_forget()`, `ocelot_mact_lookup()`, `ocelot_mact_learn_streamdata()`, `ocelot_mact_flush()`, and `ocelot_fdb_dump()`. VLAN and bridge APIs include `ocelot_port_vlan_filtering()`, `ocelot_vlan_prepare()`, `ocelot_vlan_add()`, `ocelot_vlan_del()`, `ocelot_port_bridge_join()`, `ocelot_port_bridge_leave()`, `ocelot_bridge_stp_state_set()`, and `ocelot_set_ageing_time()`.

Frame I/O APIs include `ocelot_xtr_poll_frame()`, `ocelot_can_inject()`, `ocelot_ifh_set_basic()`, `ocelot_port_inject_frame()`, and `ocelot_drain_cpu_queue()`. Port and phylink APIs include `ocelot_port_configure_serdes()`, `ocelot_phylink_mac_config()`, `ocelot_phylink_mac_link_down()`, `ocelot_phylink_mac_link_up()`, `ocelot_port_set_maxlen()`, `ocelot_get_max_mtu()`, `ocelot_init_port()`, and `ocelot_deinit_port()`.

Forwarding and offload APIs include FDB, MDB, LAG, DSA tag_8021q CPU assignment, traps, bridge flags, DSCP priority, mqprio, and mirror functions. Important local structures are `struct ocelot_mact_entry`, `struct ocelot_pgid`, and `struct ocelot_multicast`, while most persistent state lives in shared `struct ocelot` and `struct ocelot_port` definitions from included headers.

## Control flow
Initialization starts at `ocelot_init()`. It optionally resets hardware, initializes locks and workqueues, initializes stats, lists, feature detection, MAC table, VLAN table, VCAP, CPU port, optional PSFP and MAC merge support, counters, VLAN EtherType, aggregation hashing, aging, flooding PGIDs, CPU queues, and injection/extraction groups. Per-port setup through `ocelot_init_port()` configures MAC gaps, max length, VLAN tag awareness, pause frame source, learning defaults, port IDs, receive enable, and VCAP lookups.

MAC table operations select a MAC/VID tuple, issue a hardware command, and poll for completion under `mact_lock`. FDB helpers translate VID zero into reserved VLAN-unaware bridge VIDs. MAC-table dumps iterate hardware rows and columns, hide reserved VLANs, and report only entries owned by the requested port.

VLAN operations maintain a software list of `struct ocelot_bridge_vlan` entries and mirror membership into the hardware VLAN table. VLAN filtering toggles port VLAN awareness, reserved VLAN-unaware PVIDs, PVID programming, ingress drop behavior, egress tag mode, and a VCAP IS1 reclassification rule that makes S-tagged frames behave correctly for Linux 802.1Q bridge semantics.

Frame extraction reads an extraction frame header, identifies source port and length, allocates an skb, drains frame words and FCS from the extraction group, attaches optional RX timestamps, sets `offload_fwd_mark` for bridged ports, and returns an skb to the caller. Injection builds an IFH with destination, source CPU port, VLAN, QoS, and optional PTP rewrite operation, writes payload words into the injection group, pads to a buffer cell, marks EOF, writes a dummy CRC, and updates netdev Tx stats.

Bridge and LAG flows maintain source PGIDs, bridge forwarding masks, CPU destination masks, logical port IDs, aggregation PGIDs, multicast PGIDs, and LAG FDB migration. Link down disables RX and port forwarding, updates cut-through state if supported, flushes egress queues, and may reset the MAC. Link up programs MAC mode, speed, flow control, pause behavior, cut-through state, and enables forwarding.

## Dependencies
This file depends on Ocelot register definitions and helpers from `soc/mscc/*` headers, local `ocelot.h`, `ocelot_vcap.h`, `ocelot_rew.h`, and `ocelot_qs.h`. It requires register access helpers such as `ocelot_read()`, `ocelot_write()`, `ocelot_rmw()`, indexed variants, field accessors, IFH pack/unpack helpers, and VCAP filter helpers.

Linux subsystem dependencies include switchdev bridge objects, DSA FDB dump callback types, phylink, PHY/SerDes APIs, netdev stats and traffic classes, skb timestamping, PTP helpers, workqueues, regmap fields, polling helpers, spinlocks, mutexes, and netlink extack reporting.

## Integration points
The file is the shared implementation used by platform Ocelot drivers and DSA-like consumers. Its exported symbols are consumed by netdev, switchdev, DSA tag_8021q, devlink, flower, VCAP, PTP, stats, and platform-specific setup modules in the same driver family.

Hardware integration is direct register programming of ANA, QSYS, SYS, REW, DEV, QS, HSIO, and VCAP blocks. The CPU port module is integrated through PGID programming and manual QS injection/extraction groups.

## Risks
Hardware table updates require strict serialization and polling. MAC table operations use `mact_lock`; forwarding-domain updates use `fwd_domain_lock`; injection and extraction use spinlocks. Missing those locks can race table commands, PGID changes, or MMIO FIFO access.

VLAN semantics are complex because Linux bridge behavior differs from the hardware's TPID classification. The reserved VLAN range, PVID handling, egress tagging modes, and VCAP reclassification rule must stay consistent or traffic can leak between bridges, be tagged incorrectly, or be dropped unexpectedly.

Forwarding masks for bridge, DSA tag_8021q CPU ports, LAGs, multicast PGIDs, and cut-through forwarding are interdependent. Incorrect update ordering can create transient forwarding loops, blackholes, duplicate CPU delivery, or underruns.

Frame extraction/injection assumes correct word ordering, FCS handling, IFH fields, and locking. Miscomputing length, valid bytes, or skb allocation size can corrupt packets or stats. Link state transitions also require careful flushing before reset or disable.

## Test/build signals
Build signals include successful library compilation with bridge, switchdev, phylink, PTP, regmap, VCAP, DSA, and optional MRP/MAC-merge combinations selected by Kconfig.

Runtime signals include switch reset/init, per-port init, phylink up/down at 10/100/1000/2500 speeds, VLAN-aware and VLAN-unaware bridge joins, VLAN add/delete with PVID and untagged combinations, FDB add/delete/dump, MDB add/delete for IPv4/IPv6 and generic multicast, LAG join/leave/change with FDB migration, DSA tag_8021q CPU assignment, manual injection/extraction traffic, PTP RX timestamps, mirror add/delete, DSCP priority programming, mqprio setup, MTU changes, and clean deinit.
