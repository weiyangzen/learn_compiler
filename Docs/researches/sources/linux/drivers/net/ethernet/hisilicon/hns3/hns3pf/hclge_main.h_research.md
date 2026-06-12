# Research: sources/linux/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_main.h

## Purpose

`hclge_main.h` is the central private PF driver contract for the Hisilicon HNS3 `hclge` Ethernet driver. It collects register offsets, hardware capability constants, PF/VF/vport state structures, traffic-management state, MAC/FEC statistics layouts, Flow Director rule structures, VLAN bookkeeping, and cross-file function prototypes used by the PF implementation. Most files in this work item depend on it for `struct hclge_dev`, `struct hclge_vport`, register helpers, state bits, and exported PF operations.

## Important APIs and Data Structures

- Register and hardware constants cover vector registers, command queue interrupt bits, TQP ring registers, MAC frame bounds, speed capability bits, reset bits, RSS table sizing, UMV table sizing, DFX register query sizing, and memory BAR offsets.
- `enum HCLGE_DEV_STATE` defines driver state flags such as reset/service scheduling, mailbox handling, statistics updates, link updates, PTP enablement, PTP TX handling, and FEC stats updates.
- `struct hclge_mac` stores MAC identity and operational state: media type, PHY address/device, requested/current speed and duplex, autonegotiation state, FEC state, link state, Wake-on-LAN state, MDIO bus, PHY interface, and ethtool link-mode bitmaps.
- `struct hclge_dev` is the PF device root. It owns PCI/AE device pointers, command/MAC hardware state, statistics, reset state, TQP/vport allocation, interrupt vectors, service timer/work item, client pointers, traffic-management state, VLAN tables, Flow Director state, UMV accounting, MAC tunnel logs, PTP state, devlink, and RSS configuration.
- `struct hclge_vport` represents a PF or VF vport. It stores queue allocation, qset offset, bandwidth/DWRR controls, VLAN filter and tag state, vport id, NIC/RoCE handles, lifecycle bits, max packet size, VF policy info, MAC lists, and VLAN list.
- `struct hclge_tm_info`, `struct hclge_pg_info`, and `struct hclge_tc_info` describe scheduler topology, priority-to-TC mapping, priority groups, PFC bitmap, and flow-control mode.
- `struct hclge_mac_stats` and `struct hclge_fec_stats` define firmware-facing statistics layouts used by ethtool/debug paths and PFC helpers.
- Flow Director structures (`hclge_fd_cfg`, `hclge_fd_rule`, `hclge_fd_rule_tuples`, `hclge_fd_ad_data`) model key selection, tuple masks, actions, rule state, and user-defined offsets.
- VLAN structures (`hclge_vf_vlan_cfg`, `hclge_vlan_info`, `hclge_port_base_vlan_config`, TX/RX vtag configs) provide packed mailbox and driver-side VLAN contracts.
- Exported prototypes include mailbox handling, vport lifecycle, reset helpers, MAC/VLAN table restore/update helpers, traffic client notification, PTP-aware state, MAC stats update, PHY/MAC configuration helpers, and VF notification helpers.

## Control Flow

This header does not implement runtime logic except for the inline `hclge_get_queue_id()`, which maps an `hnae3_queue` back to the containing `hclge_comm_tqp` index. Its control-flow importance is architectural: initialization and reset code populate `hclge_dev`, vport setup populates `hclge_vport` and embedded `hnae3_handle`s, mailbox/traffic/MDIO/PTP files then mutate those structures through the declared helper APIs.

State bits in `hclge_dev.state`, `hclge_dev.flr_state`, and `hclge_vport.state` gate service-task dispatch, reset handling, VF liveness, PTP activity, and deferred MAC/VLAN/promiscuous updates. The prototype list defines the integration path used by implementation files: mailbox requests call vport/MAC/VLAN/reset helpers; MDIO link adjustment calls MAC speed and flow-control helpers; PTP uses `hclge_dev.ptp`; register dump code uses register constants and `hclge_read_dev()`.

## Dependencies

- Linux kernel headers for PHY, VLAN, devlink, IPv6, kfifo, filesystem/debugfs, and core types.
- Local HNS3 headers: `hclge_cmd.h`, `hclge_ptp.h`, `hnae3.h`, `hclge_comm_rss.h`, and `hclge_comm_tqp_stats.h`.
- Uses common helper macros and types such as `hnae3_set_field()`, `hnae3_handle`, `hclge_desc`, `hclge_comm_hw`, `hclge_comm_rss_cfg`, `hclge_comm_tqp`, and kernel list/spinlock/mutex/timer/workqueue primitives.

## Integration Points

- PF implementation files include this header as the main type and prototype source.
- `hclge_mbx.c` uses vport state, VF policy, VLAN/MAC helper prototypes, reset helpers, RSS configuration, and mailbox-related constants.
- `hclge_mdio.c` uses MAC/PHY fields and invokes MAC speed/duplex and flow-control helpers on PHY link changes.
- `hclge_ptp.c` relies on `hclge_dev.ptp`, PTP state bits, hardware base addresses, and the driver name.
- `hclge_regs.c` uses BAR register offsets, DFX count constants, ring/vector offsets, and `hclge_read_dev()`.
- `hclge_tm.c` uses traffic-management structures and flow-control state to program scheduler, shaper, pause, PFC, and vport queue mappings.
- Other unlisted PF files are expected to implement the many prototypes declared here.

## Risks

- This header is a wide ABI inside the driver. Changes to structure layout, enum values, register offsets, or packed mailbox structs can break multiple PF/VF paths.
- Several structures mirror firmware descriptor formats or hardware tables; endian annotations and packing must be preserved.
- `struct hclge_dev` has many shared mutable fields protected by different locks or workqueue sequencing. Callers must respect the implied locking comments, especially for `vport_lock`, `fd_rule_lock`, `mac_list_lock`, and reset semaphore usage.
- Constants such as vport count, qset count, RSS sizing, and MAC frame limits are used for bounds checking elsewhere; mismatches with firmware capabilities can cause invalid commands.
- `hclge_read_dev()` and `hclge_write_dev()` expose raw MMIO access through macros, so callers must use correct offsets and ordering.

## Test and Build Signals

- Compile coverage should include the HNS3 PF driver with this header included by all dependent translation units.
- Build failures would likely show as missing prototypes, incomplete types, enum mismatches, packed structure size changes, or firmware command descriptor layout issues.
- Runtime signals include successful PF probe, vport allocation, VF mailbox operation, reset recovery, ethtool statistics, PTP enablement, traffic class setup, VLAN/MAC programming, and register dump collection.
- Static analysis should watch for lock coverage around fields documented as protected and for structure casts into firmware descriptor buffers.
