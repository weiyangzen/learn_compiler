# Research: sources/linux/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_main.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_5aa416c6c793_0001: lines 1-9371
- chunk_2a7a76886ad0_0002: lines 9372-12943

## Synthesized Findings

### chunk_5aa416c6c793_0001 lines 1-9371

# Chunk Research: chunk_5aa416c6c793_0001

Source path: `sources/linux/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_main.c`
Line range: 1-9371

## Scope

This chunk contains the opening 9,371 lines of the HNS3 PF-side HCLGE Ethernet driver. It covers file-level includes, static tables, command queue wrappers, capability/config parsing, queue/vport allocation, packet buffer programming, MAC/link/FEC/autoneg handling, interrupt/reset/service-task orchestration, vector/RSS setup, promiscuous mode, flow director/aRFS/tc-flower offload, loopback and MAC/TQP start-stop paths, and most of the unicast/multicast MAC table management code.

The range ends in the first lines of `hclge_set_mac_addr()`. The body of that function, VLAN/MTU/reset-TQP/client-init/device-init/channel/LED/SFP/devlink-facing operation table code, and module init/exit are outside this chunk.

## APIs And Data Defined

Top-level driver metadata and constants include `HCLGE_NAME`, buffer sizing/reset timing constants, the PCI ID table `ae_algo_pci_tbl`, loopback ethtool test names, MAC statistics descriptors `g_mac_stats_string`, an LLDP manager table entry, flow-director metadata key tables, tuple key tables, the global `ae_algo`, and global workqueue pointer `hclge_wq`.

Command queue access is centralized through `hclge_cmd_send()`, which delegates to `hclge_comm_cmd_send()`. The local `hclge_cmq_ops` structure installs PF trace hooks for command send/get paths, including the special multi-descriptor trace format.

Statistics APIs include `hclge_mac_update_stats()`, ethtool stats count/string/value helpers, TQP stats aggregation through `hclge_comm_tqps_*`, FEC stats update/read helpers, and `hclge_get_mac_stat()`. MAC stats are version-sensitive: old firmware uses `HCLGE_OPC_STATS_MAC`, newer firmware queries register count and uses `HCLGE_OPC_STATS_MAC_ALL`.

Device discovery and configuration APIs include `hclge_query_function_status()`, `hclge_query_pf_resource()`, `hclge_get_cfg()`, `hclge_query_dev_specs()`, `hclge_configure()`, and `hclge_init_tc_config()`. These populate `hclge_dev`, `hnae3_ae_dev->dev_specs`, `hclge_mac`, queue descriptor counts, RSS sizes, TC/PFC state, UMV allocation targets, and feature capability bits.

Queue/vport/resource APIs include `hclge_alloc_tqps()`, `hclge_alloc_vport()`, `hclge_vport_setup()`, `hclge_map_tqp()`, `hclge_init_msi()`, `hclge_get_vector()`, `hclge_put_vector()`, `hclge_bind_ring_with_vector()`, and the ring-to-vector map/unmap wrappers. PF and VF vports are backed by `struct hclge_vport`; NIC and RoCE handles are initialized separately.

Packet buffer APIs include `hclge_buffer_alloc()` and its TX/RX/private/shared buffer calculation and command helpers. DCB/PFC support changes the allocation strategy, waterline programming, and whether private TC buffers are required.

MAC, PHY, link, and ethtool-facing link APIs include speed conversion/checking, supported/advertising link-mode construction, autoneg enable/get/restart/halt, SFP/PHY information reads, TP-port ksettings get/set, FEC set/get/stats, `hclge_mac_init()`, `hclge_cfg_mac_mode()`, `hclge_ae_start()`, `hclge_ae_stop()`, and loopback configuration helpers. Link updates notify NIC/RoCE clients and push VF link status.

Interrupt, reset, and service APIs include `hclge_misc_irq_handle()`, event classification/clearing, reset request priority selection, VF reset notification/synchronization, reset prepare/wait/rebuild/error handling, mailbox/error/reset/PTP/periodic service subtasks, and `hclge_task_schedule()`. The common service task multiplexes mailbox handling, reset handling, error recovery, PTP cleanup, link/status refresh, MAC/promisc/FD/VLAN sync, stats refresh, SFP/port update, and aRFS expiry.

RSS and classifier APIs include `hclge_get_rss()`, `hclge_set_rss()`, RSS tuple get/set, RSS TC mode initialization, `hclge_rss_init_hw()`, promisc-mode programming, flow director mode/allocation/key/action/TCAM programming, ethtool RXNFC add/delete/get/list, aRFS rule creation/expiry/clear, and tc-flower add/delete parsing.

MAC table APIs in this chunk include MAC/VLAN command status decoding, descriptor VFID bitmap updates, MAC address packing, MAC/VLAN table add/remove/lookup, UMV space allocation/accounting, per-vport UC/MC software list updates, deferred MAC table sync, full vport MAC table removal, MAC list uninitialization, manager ethertype table initialization, VF MAC configuration, MAC address readout, and `hclge_update_mac_node_for_dev_addr()`. The chunk starts but does not complete `hclge_set_mac_addr()`.

## Control Flow

Initialization-oriented flow in this range is mostly bottom-up helper construction. Firmware/device configuration is read via command descriptors, parsed into `hclge_cfg` and `hnae3_dev_specs`, then copied into `hdev`. TQPs and vports are allocated, queues are assigned to vports, TQPs are mapped to PF/VF function IDs, MSI/MSI-X state is allocated, RSS and packet buffer state are prepared, and MAC/link defaults are programmed.

Command control flow follows a consistent pattern: initialize one or more `hclge_desc` values with `hclge_cmd_setup_basic_desc()`, fill a command-specific request struct over `desc.data`, set `NEXT` flags for multi-descriptor transactions, call `hclge_cmd_send()`, decode response fields and `desc.retval`, and log/return kernel-style negative errors.

Service control flow is event-driven but serialized through `hclge_wq` and state bits. Interrupts disable vector 0, classify the cause, schedule mailbox/reset/error work, clear the relevant source, and re-enable the vector only for non-reset/non-error cases. `hclge_service_task()` processes error, reset, PTP, mailbox, and periodic subtasks, then repeats high-priority subtasks after the periodic task in case periodic rescheduling delayed them.

Reset control flow has two queues of intent: `reset_pending` for hardware-observed resets and `reset_request`/`default_reset_request` for driver-requested resets. Priority is IMP > global > function > FLR. Reset prepare notifies RoCE/NIC clients down, syncs VFs, asserts function reset or handshakes for global/IMP reset, waits for hardware reset bits to clear, rebuilds the AE device/client stack, clears causes, notifies clients back up, and retries or marks reset failure on errors.

Link control flow reads PHY state first, then MAC firmware status, updates `hdev->hw.mac.link` only on transitions, refreshes port/SFP info on link up, notifies NIC and RoCE clients, configures MAC tunnel interrupts, and pushes VF link state when VFs are alive and in automatic link mode.

Flow director control flow validates requested flow shapes, converts masks and tuples into the HCLGE X/Y TCAM encoding, configures action data before key data, updates a sorted software rule list, and uses periodic sync for deferred aRFS and failed tc-flower delete cleanup. User ethtool rules, tc-flower rules, and aRFS rules are mutually constrained through `fd_active_type`.

MAC table control flow is intentionally deferred. Netdev-facing add/remove calls update per-vport software lists under `mac_list_lock`, set `HCLGE_VPORT_STATE_MAC_TBL_CHANGE`, and let the periodic service task delete first then add addresses outside the spinlock. Failed operations are moved back for retry; overflow flags control fallback promiscuous behavior and noisy logging.

## State And Data Effects

`hdev->state` is a central bitfield for service scheduling, statistics/FEC update exclusion, link updating, reset handling/failure, down/removing state, FD table/user-def changes, FD clear-all requests, PTP state, and service initialization. Many paths are guarded by `test_and_set_bit()` or `test_and_clear_bit()` to provide single-worker behavior.

`hdev->hw.mac` stores configured and requested speed, duplex, autoneg, link, media/module type, lane count, FEC ability/mode/user mode, supported/advertising link modes, PHY pointer, MAC ID, and MAC address. This state is mutated by firmware config parsing, SFP/PHY queries, ksettings changes, FEC configuration, link update, and MAC address update paths.

`hdev->vport[]` stores PF/VF software state: NIC/RoCE handles, TQP ownership, VF info, link state, MAC/VLAN list state, UMV usage, overflow promisc flags, alive/init bits, heartbeat timestamps, and reset notification flags. `hclge_vport_start()` restores blocked MAC/VLAN config after reset and `hclge_vport_stop()` clears init/alive state.

`hdev->fd_cfg`, `fd_rule_list`, `fd_bmap`, `hclge_fd_rule_num`, `fd_active_type`, and `fd_en` represent flow-director configuration and rule ownership. `fd_rule_lock` protects list and bitmap changes; user-def offsets have per-layer reference counts and are synced to hardware when changed.

`hdev->rss_cfg` shadows RSS key, algorithm, tuple input selection, and indirection table. `hclge_set_rss()` updates the shadow table before programming hardware; `hclge_rss_init_hw()` restores the whole RSS state after setup/reset.

`hdev->vector_status`, `vector_irq`, `num_msi_left`, and `num_msi_used` track MSI/MSI-X allocation. Vector 0 is reserved for misc events; NIC vectors are allocated from the remaining PF NIC vector range and mapped to rings through hardware commands.

`hdev->mac_stats` and `hdev->fec_stats` are cumulative software counters updated from firmware. MAC/FEC updates add hardware-returned deltas or counters into persistent driver storage and expose them through ethtool/client callbacks.

UMV and multicast capacity state is split between device-wide `max_umv_size`, `priv_umv_size`, `share_umv_size`, `used_mc_mac_num`, and per-vport `used_umv_num`. `vport_lock` protects shared accounting when addresses are added or removed.

## Dependencies

This chunk depends heavily on local HNS3 headers included at the top of the file: `hclge_cmd.h`, `hclge_dcb.h`, `hclge_main.h`, `hclge_mbx.h`, `hclge_mdio.h`, `hclge_regs.h`, `hclge_tm.h`, `hclge_err.h`, `hnae3.h`, `hclge_devlink.h`, `hclge_comm_cmd.h`, and `hclge_trace.h`.

It calls common HCLGE/HNAE3 helpers from sibling modules, including command helpers (`hclge_comm_cmd_send`, `hclge_comm_cmd_reuse_desc`), RSS helpers (`hclge_comm_*rss*`), TQP stats helpers, mailbox helpers (`hclge_mbx_handler`, VF link/reset mailbox functions), traffic-management helpers (`hclge_tm_port_shaper_cfg`), PFC/DCB helpers, MAC tunnel/error helpers, debug reset dump helpers, PTP cleanup helpers, and MAC/PHY start-stop helpers.

Kernel networking dependencies include ethtool stats/tests/RSS/RXNFC/FEC/ksettings APIs, tc flower `flow_cls_offload` and `flow_rule` dissector APIs, RFS acceleration (`rps_may_expire_flow`) behind `CONFIG_RFS_ACCEL`, PHY APIs, rtnl locking, PCI MSI/MSI-X APIs, IRQ/workqueue/timer APIs, list/hlist/spinlock/mutex primitives, and linkmode helpers.

Hardware dependencies are exposed through many firmware opcodes and registers: stats queries, PF resource/config/dev-spec queries, TQP mapping, buffer allocation/waterline commands, speed/duplex/autoneg/FEC/MAC mode commands, SFP/PHY queries, reset/status commands, MAC/VLAN table commands, FD TCAM/action/key/user-def commands, RSS commands, vector-ring mapping commands, and vector/reset/error status MMIO registers.

Several functions defined in this range are forward-declared at the top and consumed later outside this chunk, especially `hclge_set_mac_mtu()`, `hclge_init_vlan_config()`, `hclge_sync_vlan_filter()`, `hclge_reset_ae_dev()`, `hclge_restore_hw_table()`, `hclge_sync_promisc_mode()`, and the eventual `hnae3_ae_ops` table.

## Risks And Invariants

Command descriptor layout and endian conversion are core invariants. Most APIs cast `desc.data` to firmware-defined structs; wrong struct size, missing `NEXT` flags, or missing `cpu_to_le*`/`le*_to_cpu` conversions would silently corrupt command semantics.

Reset/service state bits are concurrency-sensitive. A lost set/clear on `HCLGE_STATE_*_SCHED`, `HCLGE_STATE_RST_HANDLING`, `HCLGE_COMM_STATE_CMD_DISABLE`, or link/FD change bits can leave interrupts disabled, mailbox work unprocessed, FD rules stale, or clients operating during reset.

Reset ordering is fragile. Clients must be notified down before reset, VFs must be told/synchronized where possible, command queue state is disabled during reset, firmware reset-done handshakes differ by reset type and firmware version, and failure retry logic must not loop forever.

MAC table accounting must match hardware table contents. UC entries consume UMV space; MC entries may share function-ID bitmaps and optionally use `mc_mac_size`; deferred add/delete retries must not double-free list nodes or leak UMV/multicast counts.

Flow director mode exclusivity is a behavioral contract. User ethtool rules, tc-flower rules, and aRFS rules share the same hardware TCAM and cannot be freely mixed. User-def offsets are limited to one active offset per layer, enforced by reference counts.

RSS/TC sizing must stay within device specs. `hclge_init_rss_tc_mode()` requires nonzero TC queue counts no larger than the RSS indirection table size and programs hardware with log2-rounded sizes while relying on the indirection table for the real queue limit.

Loopback, MAC enable/disable, and link wait logic can block or time out. Paths intentionally poll PHY/MAC state and may return `-EBUSY`; reset and stop paths must tolerate firmware disabling MAC independently.

The line boundary cuts `hclge_set_mac_addr()` after local variable initialization. Any report about device MAC address changing is incomplete without the continuation, which likely updates pause address, old/new UC list nodes, and `hdev->hw.mac.mac_addr`.

## Unresolved Cross-Chunk References

`hclge_set_mac_addr()` begins at lines 9367-9371 but its body continues after this chunk. The visible part validates only the function signature and first local `vport` binding; return paths and state updates are outside the range.

Several prototypes declared near the top are implemented after line 9371, including VLAN configuration/sync, MTU configuration, reset AE-device rebuild, promiscuous sync, hardware table restore pieces, and later lifecycle/device-init operations.

The `hnae3_ae_ops hclge_ops` table is outside this chunk, so this range defines many callbacks without showing the final exported operation mapping to the HNAE3 core.

Device initialization and teardown are only partially visible. This chunk includes many helpers used by init/reset, but `hclge_init_ae_dev()`, `hclge_uninit_ae_dev()`, `hclge_reset_ae_dev()`, PCI map/unmap, state init/uninit, WOL, devlink, channel, LED, module EEPROM, and module init/exit code are in later lines.

VLAN and MTU behavior is mostly outside the range, although service flow calls `hclge_sync_vlan_filter()` and `hclge_mac_init()` calls `hclge_set_mac_mtu()`. Their locking, hardware commands, and interactions with MAC/VLAN table state must be resolved in the next chunk.

MAC address management is split at the boundary. This chunk covers list/table helpers and device-address list-node preparation, but the public `set_mac_addr` implementation and subsequent ioctl/VLAN code must be read later to complete netdev-facing MAC semantics.


### chunk_2a7a76886ad0_0002 lines 9372-12943

# Chunk Research: chunk_2a7a76886ad0_0002

Source path: `sources/linux/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_main.c`  
Line range: 9372-12943

## Scope

This chunk covers the tail of `hclge_set_mac_addr`, then the bulk of the PF driver's public operations and lifecycle glue:

- MII ioctl dispatch for PHY access.
- VLAN filter control, VF VLAN table updates, port-base VLAN, VLAN RX/TX offload state, and VLAN reset restore.
- MAC and hardware table restore after reset.
- RX VLAN strip, MTU, queue reset, firmware/SCC version, pause/flow-control, media, MDI/MDIX, and link mode helpers.
- NIC/RoCE client instance init/uninit and PCI/device init/uninit.
- reset prepare/done, AE device init/rebuild/uninit, WOL, RX descriptor layout, VF spoof/trust/rate state, channel/RSS changes, LED identify, promisc sync, SFP EEPROM, link diagnosis, VF config cleanup, DSCP priority lookup.
- The `hnae3_ae_ops` dispatch table, AE algorithm registration, module init/exit, and module metadata.

The range begins inside `hclge_set_mac_addr`; its signature and the initialization of `new_addr`/`vport` are immediately before line 9372. The chunk ends at the end of the file.

## Main APIs And Entry Points

- `hclge_set_mac_addr(...)` validates a new unicast MAC address, programs the pause MAC address, updates the vport MAC list under `mac_list_lock`, copies the device address, and schedules service work.
- `hclge_do_ioctl(...)` routes MII ioctl requests either to `phy_mii_ioctl` for an attached phylib PHY or to `hclge_mii_ioctl` for firmware/IMP-backed PHY access.
- `hclge_enable_vport_vlan_filter(...)`, `hclge_enable_vlan_filter(...)`, `hclge_set_vlan_filter(...)`, and `hclge_set_vf_vlan_filter(...)` are the visible VLAN filter operations exported through the AE ops table or to other hclge code.
- `hclge_en_hw_strip_rxvtag(...)` updates per-vport RX VLAN strip behavior.
- `hclge_update_port_base_vlan_cfg(...)`, `hclge_restore_vport_port_base_vlan_config(...)`, `hclge_restore_vport_vlan_table(...)`, and `hclge_uninit_vport_vlan_table(...)` manage port-base VLAN and VLAN-list state across runtime changes, reset, and teardown.
- `hclge_set_vport_mtu(...)` and `hclge_set_mtu(...)` validate PF/VF frame-size constraints, update hardware max frame size for PF, and reallocate packet buffers.
- `hclge_reset_tqp(...)` resets queue resources through the RCB reset command when supported, otherwise per-TQP reset commands.
- `hclge_cfg_flowctrl(...)`, `hclge_get_pauseparam(...)`, and `hclge_set_pauseparam(...)` implement link pause negotiation and ethtool pause configuration.
- `hclge_init_client_instance(...)` and `hclge_uninit_client_instance(...)` attach or detach KNIC and RoCE clients.
- `hclge_init_ae_dev(...)`, `hclge_reset_ae_dev(...)`, and `hclge_uninit_ae_dev(...)` are the main AE device lifecycle hooks.
- `hclge_get_channels(...)`, `hclge_set_channels(...)`, `hclge_set_led_id(...)`, `hclge_get_link_mode(...)`, `hclge_gro_en(...)`, `hclge_get_module_eeprom(...)`, `hclge_get_link_diagnosis_info(...)`, `hclge_clean_vport_config(...)`, `hclge_get_dscp_prio(...)`, WOL getters/setters, and VF spoof/trust/rate setters are registered in `hclge_ops`.
- `hclge_init()` creates the global workqueue and registers the AE algorithm; `hclge_exit()` unregisters it and destroys the workqueue.

## Control Flow

The visible tail of `hclge_set_mac_addr` rejects zero, broadcast, and multicast MAC addresses. It programs pause address state first. If the MAC-list update fails, it rolls pause configuration back to the old address for non-initial calls. The device address copy and MAC-list mutation are protected by `vport->mac_list_lock` so the set-rx-mode path cannot remove the address concurrently. A successful change schedules the service task.

MII ioctl flow is simple: firmware/IMP PHY access supports `SIOCGMIIPHY`, `SIOCGMIIREG`, and `SIOCSMIIREG`; an attached `phydev` delegates to phylib. Unsupported commands return `-EOPNOTSUPP`.

VLAN control has several layers. `hclge_set_vlan_filter_ctrl` reads current firmware VLAN filter state, modifies selected bits, and writes it back. `hclge_set_vport_vlan_filter` applies version and capability-specific egress/ingress/bypass settings. `hclge_need_enable_vport_vlan_filter` decides whether a vport should have filtering enabled based on port-base VLAN, trusted VF promiscuous requests, PF user unicast promiscuity, requested filter state, device VLAN-filter modify capability, and whether nonzero VLANs exist in `vport->vlan_list`.

VLAN table programming splits VF and PF/port tables. `hclge_set_vf_vlan_common` sends two-descriptor VF bitmap commands and handles firmware response codes, including the "VF VLAN table full" case by setting `hdev->vf_vlan_full`. `hclge_set_vlan_filter_hw` validates VLAN IDs, updates the VF VLAN table, updates the in-memory `hdev->vlan_table` bitmap, counts remaining users of that VLAN, and only updates the port VLAN table on first add or last delete.

Vport VLAN-list operations preserve desired software state separately from hardware state. `hclge_add_vport_vlan_table` records a VLAN and whether it was written to hardware. `hclge_rm_vport_all_vlan_table` optionally deletes list entries or just marks them not written. `hclge_add_vport_all_vlan_table`, `hclge_restore_vport_vlan_table`, and `hclge_sync_vlan_filter` reapply deferred or failed entries later. Failed deletes during reset are recorded in `vport->vlan_del_fail_bmap` and retried in bounded batches of 60 entries.

Port-base VLAN changes first update RX/TX offload configuration, then change hardware VLAN filter entries if needed. Enabling port-base VLAN removes normal vport VLAN filters and forces VLAN 0 removal; disabling forces VLAN 0 add, removes the old port-base VLAN, and restores saved vport VLAN-list entries. On older devices the PF pushes port-base VLAN state to alive VFs or records a need-notify bit.

Reset restore flow converts active MAC nodes back to `TO_ADD`, removes pending delete nodes, marks the PF MAC table as changed, restores VF port-base VLAN and PF VLAN tables, marks flow-director rules changed, and calls flow-director restore. AE reset prepare retries `hclge_reset_prepare`, marks reset handling, disables the misc vector, and disables command use. Reset done reenables the vector, rebuilds, clears the reset type, and releases `reset_sem`.

MTU flow computes max frame size as MTU plus Ethernet header, FCS, and two VLAN headers. VF MTU requests only update per-vport `mps` and must not exceed PF `hdev->mps`. PF MTU requests must be at least every VF `mps`; the code takes clients down, programs hardware, updates PF/vport `mps`, reallocates buffers, then brings clients up.

Queue reset first disables PF TQPs for PF handles. It sends an RCB reset command over the first global queue ID and the handle's queue count. If firmware reports RCB reset unsupported, it falls back to per-queue reset/deassert commands and polls ready status with sleeps.

Device initialization is a long ordered bring-up in `hclge_init_ae_dev`: allocate and attach `hdev`, initialize locks/semaphore, initialize PCI and command queues, clear hardware resources, query caps/specs, configure device, set up MSI/misc IRQ, allocate and map TQPs/vports, configure copper PHY or MDIO, initialize UMV/MAC/TSO/GRO/VLAN/TM/RSS/manager/FD/PTP, update port info, initialize work/timer state, clear event and reset causes, process preexisting hardware errors, optionally request delayed reset, enable RXD advanced layout and WOL, initialize devlink, set runtime state, enable misc IRQ/vector, and schedule service. Error labels unwind PTP, MDIO, IRQ, command, PCI, and lock resources according to how far init progressed.

`hclge_reset_ae_dev` performs a reduced rebuild after reset: clear stats and, for IMP/global resets, clear VLAN/UMV in-memory table state, reinitialize commands, maps, MAC/TP/TSO/GRO/VLAN/TC/TM/RSS/manager/FD/PTP, clear logged hardware errors, reenable NIC/RoCE RAS interrupts, clear vport alive state, restore VF spoof and rate settings, reenable RXD advanced layout, and reapply WOL config. `hclge_uninit_ae_dev` resets VF rate/VLAN, stops state and work, tears down PTP/RXD/MAC/FD/MDIO/interrupts/command/devlink/PCI/VLAN-list state, destroys the vport lock, and clears `ae_dev->priv`.

Client init registers KNIC first and then opportunistically initializes RoCE if supported and both clients are known. Both client init paths detect races with resets by comparing reset counters and checking `HCLGE_STATE_RST_HANDLING`; on failure they wait for reset completion before uninitializing. Uninit removes RoCE before KNIC and waits for reset/link-update quiescence where needed.

The ethtool-style helpers are mostly direct wrappers: channel changes update requested RSS size, TM vport mapping, RSS TC mode, and optionally rebuild the RSS indirection table; LED identify sends an LED command for active/inactive states; link mode copies cached supported/advertising bitmaps; GRO toggles `hdev->gro_en` and rolls back on command failure; SFP EEPROM reads require fiber media and module presence, then read chunks through six command descriptors; link diagnosis is version-gated above device version 2.

The file closes by wiring this chunk's functions and many earlier/later functions into `hclge_ops`. `hclge_init` creates `hclge_wq` and calls `hnae3_register_ae_algo`; `hclge_exit` uses the hnae3 unload lock while unregistering the algorithm and destroying the workqueue.

## State And Data

- `hdev->state` and `vport->state` bitmaps coordinate reset, service, MAC/VLAN/promisc changes, client registration, link update, removal, and alive/init state.
- `hdev->vport_lock` protects VLAN list/table state, vport MPS constraints, and reset-time VLAN delete bitmaps. `vport->mac_list_lock` protects UC/MC MAC lists and the device MAC address update path.
- `hdev->vlan_table[vlan_id]` tracks which vports use each VLAN so the port VLAN table is programmed only when needed. `hdev->vf_vlan_full` records firmware-reported VF VLAN table exhaustion.
- Each `hclge_vport` has `vlan_list` entries with `vlan_id` and `hd_tbl_status`, `vlan_del_fail_bmap`, `port_base_vlan_cfg`, RX/TX VLAN offload config, `mps`, and `vf_info` fields for spoof, trust, promiscuous requests, and max TX rate.
- `hdev->vlan_type_cfg` stores RX/TX VLAN protocol types initialized to 802.1Q.
- `hdev->hw.mac` holds PHY, media, flow-control, WOL, link-mode, speed/duplex/autoneg/lane, and MAC address state.
- `hdev->tm_info.fc_mode` and `hdev->fc_mode_last_time` capture current and user-requested pause mode.
- `hdev->reset_type`, `reset_level`, `reset_pending`, `reset_sem`, `reset_timer`, `rst_stats`, and command `comm_state` coordinate reset prepare/rebuild.
- `hdev->nic_client`, `hdev->roce_client`, and per-vport `nic.client`/`roce.client` bind HNAE3 clients to PF resources.
- `hclge_ops` is the function-pointer contract exposed to the HNAE3 core; `ae_algo` combines that ops table with the PCI ID table.

## Dependencies

This chunk depends on command-descriptor infrastructure: `hclge_cmd_setup_basic_desc`, `hclge_comm_cmd_reuse_desc`, `hclge_cmd_send`, `hclge_comm_cmd_init`, `hclge_comm_cmd_uninit`, opcode-specific request structs, little-endian conversions, and bitfield helpers.

It depends on hns3/hnae3 core types and helpers: `struct hnae3_handle`, `hnae3_ae_dev`, `hnae3_client`, `hnae3_ae_ops`, client init flags, unload locks, capability bits, device versions/specs, RSS helpers, reset helpers, and port-base VLAN state enums.

Kernel networking and PCI dependencies include netdev/ethtool structures, MII ioctl data, phylib (`phy_mii_ioctl`, `phy_set_asym_pause`, `phy_start_aneg`, `phy_read`, `phy_write`), VLAN constants, link mode bitmaps, workqueues/timers, IRQ/vector APIs, PCI region/I/O/DMA/SR-IOV helpers, devm/pcim mapping, mutexes, spinlocks, semaphores, bitmaps, lists, KFIFO, and module init/exit macros.

Many direct callees are outside this chunk: MAC table operations, service scheduling, reset prepare/rebuild, TM/DCB/RSS/FD/PTP/devlink, mailbox notification, promisc mode commands, UMV space, buffer allocation, hardware error handling, MSI/misc IRQ setup, RoCE base info, PHY/MAC init, TQP allocation/mapping, and debug/stat operations.

## Risks And Edge Cases

- The range starts in the middle of `hclge_set_mac_addr`; the local initialization and function signature must be read from the previous chunk.
- `hclge_set_mac_addr` programs pause address before MAC-list update and rolls it back only for non-initial address changes. Initial-address failure leaves no old pause address to restore.
- VLAN filter enablement is capability and device-version sensitive. In particular, ingress port filter behavior differs when `HNAE3_DEV_SUPPORT_PORT_VLAN_BYPASS_B` or `HNAE3_DEV_SUPPORT_VLAN_FLTR_MDF_B` is present.
- `hclge_set_vlan_filter_hw` updates VF firmware state before in-memory port VLAN bitmaps. If the later port VLAN command fails, VF state and `hdev->vlan_table` may already have changed.
- VLAN delete retry state returns `-EBUSY` during reset handling and relies on service sync to reconcile hardware with stack state later.
- `hclge_rm_vport_vlan_table` can issue hardware deletes while callers already hold `vport_lock`; the locking convention is external to that helper and must be followed carefully.
- Port-base VLAN state uses `old_vlan_info`, `vlan_info`, and `tbl_sta` to recover from partial operations and resets. Incorrect ordering can restore the wrong VLAN after reset.
- `hclge_update_port_base_vlan_cfg` updates VLAN offload before hardware VLAN filter entries; a later filter failure leaves offload state already changed.
- `hclge_reset_tqp_cmd` resets `reset_try_times` after each queue, but the timeout check uses the post-incremented counter. This is intentional-looking but sensitive to off-by-one changes.
- `hclge_reset_rcb` assigns `req = (struct hclge_reset_cmd *)desc.data` before `hclge_cmd_setup_basic_desc(&desc, ...)`; since `req` only points into stack storage, this works only if descriptor setup does not relocate `desc.data`.
- `hclge_cfg_flowctrl` dereferences `phydev` without a null check. Callers must only use it when `hdev->hw.mac.phydev` exists.
- `hclge_get_mdix_mode` writes PHY pages and assumes later reads succeed; failures are not checked, so invalid bus reads can be interpreted as register values.
- Client init/uninit waits for reset state with sleep loops. Progress depends on reset code outside this chunk clearing the relevant state bits.
- `hclge_init_ae_dev` has many staged resources; adding new resources requires matching unwind and `hclge_uninit_ae_dev` teardown ordering.
- VF spoof check enable can succeed even when warnings indicate VLAN or MAC tables are full, possibly causing VF transmit drops.
- `hclge_set_vf_trust` only updates software state and schedules promisc sync. Actual hardware promisc changes happen asynchronously in service work.
- `hclge_set_wol` clears `wol_current_mode` on firmware failure but does not restore the previous mode value, so failed updates lose the prior software WOL setting.
- `hclge_get_sfp_eeprom_info` casts `offset` to `u16` for firmware. Larger offsets are truncated unless the caller or firmware contract limits the range.

## Unresolved Cross-Chunk References

- The beginning of `hclge_set_mac_addr` and all helpers that create/update MAC nodes before line 9372 are outside this chunk.
- `hclge_task_schedule`, service task processing, and the actual sync paths for MAC, VLAN, promisc, mailbox, and reset work are defined outside this range.
- Command opcodes, request/response struct layouts, constants such as bitmap sizes, capability bits, and state bit definitions are in headers or other chunks.
- The full implementations of reset prepare/rebuild, `hclge_reset_prepare`, `hclge_reset_rebuild`, `hclge_get_reset_level`, and reset event scheduling are outside this chunk.
- MAC/PHY/FEC/autoneg helpers used by the ops table, including `hclge_mac_init`, `hclge_tp_port_init`, PHY ksettings, and FEC operations, are outside this chunk.
- TM/DCB/RSS/FD/PTP/devlink initialization and teardown routines called during init/reset/uninit are external to this slice.
- VF lookup, mailbox notification, VF MAC/link config, VF state initialization, and SR-IOV enable/disable paths that call `hclge_clean_vport_config` are outside this chunk.
- Statistics, register dump, debug read functions, flower classifier support, hardware RAS handling, and command queue stat operations are referenced in `hclge_ops` but implemented elsewhere.
- The PCI ID table `ae_algo_pci_tbl`, global workqueue users, and HNAE3 algorithm registration internals are outside this chunk.

