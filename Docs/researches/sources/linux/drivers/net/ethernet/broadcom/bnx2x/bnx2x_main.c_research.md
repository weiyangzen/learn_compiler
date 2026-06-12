# Research: sources/linux/drivers/net/ethernet/broadcom/bnx2x/bnx2x_main.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_e30f521e3f6c_0001: lines 1-9288
- chunk_40532d160986_0002: lines 9289-15476

## Synthesized Findings

### chunk_e30f521e3f6c_0001 lines 1-9288

# Chunk Research: chunk_e30f521e3f6c_0001

Source path: `sources/linux/drivers/net/ethernet/broadcom/bnx2x/bnx2x_main.c`
Line range: 1-9288

## Scope

This chunk is the opening and first major body of the QLogic/Broadcom `bnx2x` Ethernet driver main translation unit. It covers module metadata, PCI IDs, module parameters, low-level register/DMAE helpers, firmware/MCP diagnostics, interrupt and attention handling, link and multi-function management, slow-path queue/event processing, NIC initialization through common/port/function phases, memory allocation, MAC/VLAN programming, queue setup/teardown, and the first unload/reset helpers through `bnx2x_func_wait_started()`.

The chunk is executable driver code for PF and VF-related paths, but most full probe/open/close/remove logic is outside this line range.

## APIs and Entry Points

- Module/device metadata: firmware filenames and `MODULE_FIRMWARE()` entries for E1/E1H/E2 firmware variants; module parameters `bnx2x_num_queues`, `disable_tpa`, `int_mode`, `dropless_fc`, `mrrs`, and `debug`; board names and `bnx2x_pci_tbl`.
- Global/shared state declared here: `bnx2x_wq`, `bnx2x_iov_wq`, `dmae_reg_go_c[]`, `bnx2x_prev_sem`, and `bnx2x_prev_list`.
- DMAE and register helpers: `bnx2x_post_dmae()`, `bnx2x_dmae_opcode*()`, `bnx2x_prep_dmae_with_comp()`, `bnx2x_issue_dmae_with_comp()`, `bnx2x_write_dmae()`, `bnx2x_read_dmae()`, and internal indirect-register/firmware-memory write helpers.
- Diagnostics and failure handling: `bnx2x_mc_assert()`, `bnx2x_fw_dump_lvl()`, `bnx2x_panic_dump()`, FLR cleanup helpers, parity-check helpers, and hardware attention handlers.
- Interrupt APIs: `bnx2x_int_enable()`, `bnx2x_int_disable_sync()`, `bnx2x_interrupt()` for legacy/shared IRQ, `bnx2x_msix_sp_int()` for the slow-path MSI-X vector, `bnx2x_igu_ack_sb()`, and status-block initialization/coalescing helpers.
- Link/MCP APIs: `bnx2x_acquire_hw_lock()`, `bnx2x_release_hw_lock()`, GPIO/SPIO accessors, `bnx2x_initial_phy_init()`, `bnx2x_link_set()`, `bnx2x_force_link_reset()`, `bnx2x_link_test()`, `bnx2x__link_status_update()`, `bnx2x_fw_command()`, `bnx2x_update_mng_version()`, and `bnx2x_update_mfw_dump()`.
- Slow-path and queue APIs: `bnx2x_sp_event()`, `bnx2x_sp_post()`, event-ring dispatch, multicast/classification/rx-mode completion handlers, `bnx2x_set_eth_mac()`, `bnx2x_setup_leading()`, `bnx2x_set_int_mode()`, `bnx2x_setup_queue()`, and `bnx2x_stop_queue()`.
- Hardware lifecycle APIs: `bnx2x_func_init()`, `bnx2x_pre_irq_nic_init()`, `bnx2x_post_irq_nic_init()`, `bnx2x_init_hw_common_chip()`, `bnx2x_init_hw_func_cnic()`, `bnx2x_alloc_mem()`, `bnx2x_alloc_mem_cnic()`, `bnx2x_free_mem()`, `bnx2x_free_mem_cnic()`, `bnx2x_reset_hw()`, `bnx2x_send_unload_req()`, and `bnx2x_send_unload_done()`.

## Control Flow

- DMAE commands are built from source/destination type, endian mode, port/VN, error policy, and optional PCI completion. `bnx2x_issue_dmae_with_comp()` serializes commands with `bp->dmae_lock`, posts to `INIT_DMAE_C(bp)`, and polls a DMA completion word unless recovery state or timeout aborts the operation.
- Interrupt handling splits by mode. `bnx2x_interrupt()` acknowledges the interrupt, schedules NAPI for fastpath queue bits, calls CNIC IRQ handlers when present, and queues `sp_task` for default status block work. `bnx2x_msix_sp_int()` disables/acks the default SB vector, optionally calls CNIC, then schedules `sp_task`.
- `bnx2x_sp_task()` reads default status block indices, handles asserted/deasserted attentions, processes event-ring completions, acknowledges the default SB, and sends deferred AFEX VIFSET ACKs.
- Attention flow tracks `bp->attn_state`. Asserted bits are masked in AEU, link/NIG and GPIO/general attentions are handled, then HC/IGU is acknowledged. Deasserted bits acquire the MCP access lock, read AEU signatures, dispatch per-group handlers for hardware blocks, parity, MCP/MC asserts, MFW events, DCBX/AFEX/EEE events, and finally unmask AEU bits.
- Link flow is mediated by MCP/PHY locks. Initial PHY init adjusts requested flow control and loopback settings, calls `bnx2x_phy_init()`, updates dropless FC and advertised pause state, starts statistics/link reporting, and queues periodic work. Link attentions stop stats, call `bnx2x_link_update()`, recalculate congestion management, report link, and notify multi-function peers.
- Slow-path ring flow uses `bp->spq_lock` and atomic credits split between CQ-completing and EQ-completing ramrods. `bnx2x_sp_post()` writes an SPQE, decrements the appropriate credit, and updates the XSTORM producer. Queue ramrod completions return credits in `bnx2x_sp_event()` or `bnx2x_eq_int()`.
- Event-ring dispatch recognizes VF/PF mailbox, statistics, CFC delete, DCB traffic stop/start, function update/start/stop, AFEX VIF list, timesync, RSS, MAC/VLAN/classification, multicast, and rx-mode completions. Unknown events are logged and processing continues.
- Hardware init is phased. Common init resets blocks and chip-wide resources, configures PXP/PXP2/ILT/endianity/DMAE/Storms/QM/BRB/PRS/SDM/SEM/PBF/SRC/CDU/CFC/HC/IGU/NIG, enables block attentions/parity, and optionally initializes common PHY. Port init applies port-specific block initialization, BRB/PBF thresholds, parser/NIG header policy, AEU masks, LLFC/pause, fan attention, and PTP capability. Function init performs FLR cleanup, ILT/context programming, searcher/NIC mode setup, IGU/PGLUE/CFC enables, block init, status block cleanup, and PHY probing.
- Queue setup is a state-machine sequence: reset/ack SB, INIT transition with HC/context parameters, SETUP transition with RX/TX/general flags, then TX-only setup for additional CoS. Queue stop tears down TX-only CIDs first, then halts, terminates, and deletes the primary CFC entry.
- Unload/reset flow in this chunk begins with queue/function/port reset helpers, MCP unload request/done commands, WOL programming, and `bnx2x_func_wait_started()` synchronization for PMF DCBx TX stop/start transactions.

## State and Data

- `struct bnx2x` is the central mutable state: PCI device, netdev, chip/common flags, PF/VF identity, interrupt block and mode flags, firmware mailbox state, link params/vars, MF config, status blocks, fastpath queues, SPQ/EQ rings, ILT/context memory, slowpath memory, stats state, CNIC state, AFEX/VLAN data, and recovery flags.
- Hardware state is accessed almost entirely through `REG_RD`, `REG_WR`, `REG_WR8`, `REG_WR16`, `SHMEM_RD/WR`, `SHMEM2_RD/WR`, `MF_CFG_RD`, DMAE, and PCI config-space helpers.
- Synchronization primitives visible in this chunk include mutexes (`fw_mb_mutex`, `drv_info_mutex`), spinlocks (`dmae_lock`, `spq_lock`), hardware/MCP locks, PHY lock helpers, RCU for `cnic_ops`, memory barriers around interrupt/SPQ/EQ producer ordering, and workqueue/timer scheduling.
- Status block state is mirrored between host memory and Cstorm internal memory. Default SB indices drive slow-path work; per-FP SBs drive NAPI and queue coalescing.
- Multi-function state is sourced from shared memory and stored in `bp->mf_config`, `bp->mf_mode`, `bp->mf_ov`, `bp->path_has_ovlan`, `bp->afex_def_vlan_tag`, and congestion-management structures.
- Memory allocation state includes slowpath, SPQ, EQ, context pages, ILT lines and client page tables, CNIC status/T2/ILT memory, and firmware decompression buffers.

## Dependencies

- Local headers provide most driver types, macros, register constants, state machines, and helpers: `bnx2x.h`, `bnx2x_init.h`, `bnx2x_init_ops.h`, `bnx2x_cmn.h`, `bnx2x_vfpf.h`, `bnx2x_dcb.h`, `bnx2x_sp.h`, and `bnx2x_fw_file_hdr.h`.
- Linux subsystems used directly include PCI, netdevice/NAPI, IRQ/MSI/MSI-X, DMA mapping, workqueues/timers, firmware loading, VLAN, ethtool/MII, CRC/checksum, zlib/vmalloc, RCU, and kernel timestamp/PTP forward declarations.
- Link/PHY functions such as `bnx2x_phy_init()`, `bnx2x_link_update()`, `bnx2x_link_reset()`, `bnx2x_handle_module_detect_int()`, and `bnx2x_phy_probe()` are defined outside this chunk.
- Slow-path object/state-machine APIs such as `bnx2x_queue_state_change()`, `bnx2x_func_state_change()`, `bnx2x_init_queue_obj()`, `bnx2x_init_func_obj()`, VLAN/MAC/mcast/rx-mode object methods, and DCBX handlers are external to this chunk.
- SR-IOV/VF support is interleaved through external helpers including `bnx2x_iov_*`, `bnx2x_vfpf_*`, `bnx2x_vf_mbx_schedule()`, `bnx2x_schedule_iov_task()`, and `bnx2x_timer_sriov()`.
- CNIC integration depends on `struct cnic_ops`, `struct cnic_eth_dev`, and later CNIC code in the same source file beyond this chunk.

## Risks and Invariants

- Register programming order is critical. Several paths use explicit barriers, delays, or polling for PXP2, ATC, CFC, IGU cleanup, DMAE completion, Timer scan-off, and SPQ/EQ producer visibility; removing those waits can race firmware or hardware state machines.
- The chunk contains many chip-generation branches. E1/E1H/E2/E3, HC vs IGU, backward-compatible interrupt mode, PF vs VF, SR-IOV, CNIC, FCoE, and MF modes often require different registers and memory layouts.
- Error paths can deliberately panic or continue depending on `BNX2X_STOP_ON_ERROR`. Some failures only log and proceed, while others call `bnx2x_panic()` or schedule reset/recovery.
- `bnx2x_sp_post()` and event completion accounting rely on matching common/contextless ramrods with EQ credits and connection ramrods with CQ credits. A mismatch can exhaust credits or overrun rings.
- MCP mailbox commands are synchronous with a finite poll limit. Timeout causes firmware dump and zero return, which may be ambiguous to callers that expect an MCP reset/load/unload code.
- GPIO/SPIO/AEU/PHY access relies on hardware locks, but several call sites ignore lock acquisition return values, so timeout or contention can still lead to register writes.
- `bnx2x_panic_dump()` and debug paths read large amounts of hardware/ring state and can be unsafe or noisy if called while PCI is offline; firmware dump partially guards against PCI channel offline.
- `bnx2x_update_mfw_dump()` stores `ktime_get_real_seconds()` in a 32-bit shared-memory field and explicitly notes possible year-2038 truncation.
- The line range ends before the full cleanup/remove/load paths, so resource lifetime reasoning is incomplete without later chunks.

## Unresolved Cross-Chunk References

- `bnx2x_disable_ptp()`, `bnx2x_stop_ptp()`, `bnx2x_chip_cleanup()`, parity recovery, periodic RTNL work, previous-driver unload, probe/remove, PCI error recovery, module init/exit, CNIC registration, and hardware timestamp/PTP implementation all occur after line 9288.
- The open/load/close/unload callers that drive `bnx2x_alloc_mem()`, `bnx2x_pre_irq_nic_init()`, `bnx2x_post_irq_nic_init()`, `bnx2x_setup_queue()`, `bnx2x_stop_queue()`, and `bnx2x_send_unload_req()` are outside this chunk.
- Many helper implementations are declared in included headers or other files: common TX/RX/NAPI routines, interrupt allocation, firmware parsing/loading, queue/function object state machines, link/PHY, DCBX, SR-IOV, CNIC, stats, and PTP.
- The chunk starts at the file beginning and ends cleanly after `bnx2x_func_wait_started()` returns; the next source line starts the PTP disable helper, so PTP-supported state set in `bnx2x_init_hw_port()` is not fully explained here.


### chunk_40532d160986_0002 lines 9289-15476

# Chunk Research: chunk_40532d160986_0002

Source: `sources/linux/drivers/net/ethernet/broadcom/bnx2x/bnx2x_main.c`
Line range: 9289-15476

## Scope

This chunk is the final portion of `bnx2x_main.c`. It covers device cleanup/unload, parity and PCI error recovery, previous-driver unload cleanup, hardware-information discovery, netdevice operations, PCI probe/remove/shutdown/module lifecycle, CNIC integration, and PTP/PHC timestamp support. The chunk begins just after the tail of `bnx2x_func_wait_started()` and ends at the end of file after `bnx2x_init_ptp()`.

## APIs and Entry Points

- `bnx2x_chip_cleanup(bp, unload_mode, keep_link)`: public cleanup path used during NIC unload. It drains TX queues, removes MAC/VLAN/multicast filters, sends MCP unload request/done messages, stops queues, stops PTP, disables interrupts/NAPI, frees IRQs, resets hardware when the PCI channel is still online, and reports unload completion.
- `bnx2x_disable_close_the_gate()`, `bnx2x_process_kill()`, `bnx2x_leader_reset()`, `bnx2x_parity_recover()`: parity/process-kill recovery helpers. Recovery is coordinated through leader locks, shared reset state, and delayed rtnl work.
- `bnx2x_udp_tunnel_sync()` plus `bnx2x_udp_tunnels`: netdev UDP tunnel offload integration for one VXLAN and one Geneve destination port, open-only.
- `bnx2x_sp_rtnl_task()` and `bnx2x_period_task()`: delayed work handlers for rtnl-protected slow-path actions, recovery, tx-timeout reload, RX mode updates, SR-IOV enablement, management-version updates, DCBX periodic link work, and related service actions.
- Previous unload helpers: `bnx2x_prev_unload()`, `bnx2x_prev_unload_common()`, `bnx2x_prev_unload_uncommon()`, `bnx2x_do_flr()`, and path bookkeeping helpers around `bnx2x_prev_list`.
- Hardware discovery/setup helpers: `bnx2x_get_common_hwinfo()`, `bnx2x_get_igu_cam_info()`, `bnx2x_get_port_hwinfo()`, `bnx2x_get_hwinfo()`, `bnx2x_init_bp()`, `bnx2x_init_dev()`.
- Netdevice operations: `bnx2x_open()`, `bnx2x_close()`, `bnx2x_set_rx_mode()`, `bnx2x_set_rx_mode_inner()`, MDIO read/write/ioctl, address validation, physical port ID, feature checks, VLAN add/remove/reconfigure, and `bnx2x_netdev_ops`.
- Firmware loading APIs: `bnx2x_check_firmware()`, endian conversion/preparation helpers, `bnx2x_init_firmware()`, `bnx2x_release_firmware()`, and `bnx2x_func_sp_drv`.
- PCI/module lifecycle APIs: `bnx2x_init_one()`, `__bnx2x_remove()`, `bnx2x_remove_one()`, EEH callbacks, `bnx2x_shutdown()`, `bnx2x_pci_driver`, `bnx2x_init()`, `bnx2x_cleanup()`.
- CNIC APIs: `bnx2x_cnic_probe()`, `bnx2x_register_cnic()`, `bnx2x_unregister_cnic()`, `bnx2x_cnic_sp_queue()`, `bnx2x_drv_ctl()`, `bnx2x_get_fc_npiv()`, `bnx2x_setup_cnic_irq_info()`, `bnx2x_setup_cnic_info()`, and `bnx2x_cnic_notify()`.
- PTP/PHC APIs: `bnx2x_disable_ptp()`, `bnx2x_stop_ptp()`, `bnx2x_register_phc()`, `bnx2x_ptp_adjfine()`, `bnx2x_ptp_adjtime()`, `bnx2x_ptp_gettime()`, `bnx2x_ptp_settime()`, `bnx2x_hwtstamp_set()`, `bnx2x_hwtstamp_get()`, `bnx2x_configure_ptp_filters()`, `bnx2x_init_ptp()`, `bnx2x_set_rx_ts()`, and the async TX timestamp work item `bnx2x_ptp_task()`.

## Control Flow

### Normal unload and cleanup

`bnx2x_chip_cleanup()` is the central unload cleanup sequence. It first drains all TX fastpath queues, waits briefly for hardware to discard old TX messages, removes ETH and UC MACs, removes VLANs for non-E1x devices, disables LLH, and schedules a drop-all RX mode/multicast delete while holding `netif_addr_lock_bh()`. It then performs SR-IOV chip cleanup, asks MCP for an unload reset code, waits for the function to start, stops all Ethernet and CNIC queues, waits for pending slow-path completions, sends a function-stop ramrod, stops/unregisters PTP if supported, stops netif/NAPI/IRQs if not already stopped, resets hardware unless the PCI channel is offline, and finally sends unload-done to MCP.

The PTP stop order is deliberately late: TX queues and the function-stop ramrod finish before `bnx2x_stop_ptp()` cancels the timestamp work and disables PTP registers. This avoids scheduling into a cancelled PTP work item and avoids conflicting with firmware PTP register access during function stop.

### Parity/process-kill recovery

Recovery is a state machine over `bp->recovery_state`. In `BNX2X_RECOVERY_INIT`, `bnx2x_parity_recover()` checks parity attentions, attempts to acquire the leader lock, marks reset-in-progress/global reset, unloads the NIC with `UNLOAD_RECOVERY`, and moves to `BNX2X_RECOVERY_WAIT`. In wait state, a leader waits for all relevant functions to go down before `bnx2x_leader_reset()`; non-leaders poll reset completion, can take over leadership if the former leader disappears, and reload the NIC after reset completion.

`bnx2x_leader_reset()` may use a fake MCP load sequence for non-global resets to make the driver owner of hardware, then calls `bnx2x_process_kill()`. The process-kill path waits for PXP/Tetris buffers and read requests to drain, closes gates 2/3/4, polls IGU pending writes on newer chips, clears `MISC_REG_UNPREPARED`, prepares MCP/PXP, resets chip blocks via reset register masks, clears PGLUE errors, restores MCP shared memory state for global resets, and reopens gates.

Failure escalates through `bnx2x_recovery_failed()`, which detaches the netdevice, blocks future ifup by setting reset-in-progress, powers the device to D3hot, and marks `BNX2X_RECOVERY_FAILED`.

### Slow-path rtnl work

`bnx2x_sp_rtnl_task()` runs under `rtnl_lock()` and requires `netif_running()`. It gives recovery and TX-timeout reset priority by clearing pending slow-path rtnl state before reset. TX timeout forces link down, unloads, and reloads, with a retry path for `-ENOMEM`. Other bits trigger TC setup, AFEX function update, fan-failure detach/close, VF-PF multicast/channel actions, RX mode update, hypervisor VLAN propagation, DCBX TX stop/resume, management-version update, and SVID update. SR-IOV enablement is performed after dropping rtnl because that path manages locking internally.

`bnx2x_period_task()` is skipped for stopped devices and slow/emulation chips. For PMF functions it calls link periodic work under the PHY lock and requeues itself every second.

### Previous-driver unload

`bnx2x_prev_unload()` is invoked during PF initialization after reading MCP mailbox sequence. It cleans PGLUE errors, releases stale hardware/NVRAM/access locks, sends an MCP unload request, and chooses common or uncommon previous-unload handling based on MCP response or EEH path marking. Common unload may close MAC RX, disable LLH filters, detect/advance old UNDI producers, block FW host writes, wait for BRB to drain, reset common hardware, restore MAC register values, mark the path in `bnx2x_prev_list`, and complete MCP unload. Uncommon unload prefers FLR if firmware matches and FLR is supported; otherwise it closes MCP and may ask the caller to wait/retry.

The global `bnx2x_prev_list` tracks per bus/slot/path cleanup and EEH/AER status behind `bnx2x_prev_sem`. Cleanup frees this list in module exit.

### Probe, setup, and remove

`bnx2x_init_one()` computes estimated CoS and status-block counts from PCI ID/MSI-X capability, allocates a multiqueue netdevice, records PF/VF/CNIC basic state, calls `bnx2x_init_dev()`, then `bnx2x_init_bp()`. It maps doorbells, performs VF acquire or PF doorbell ioremap, initializes SR-IOV, computes QM CID count, disables FCoE for E1x, configures interrupt mode, registers the netdevice, adds the FCoE SAN MAC when enabled, logs link status, and marks OS driver state disabled for non-storage-only personalities.

`bnx2x_init_dev()` handles PCI enable/resources, DMA mask, BAR0 mapping, PF number discovery, indirect register cleanup, netdev ops/features, VLAN/GSO/tunnel feature flags, DCBNL ops, MTU bounds, and MDIO method setup. Error labels unwind PCI regions/device state but BAR0 mapping is only reached after those labels, so callers handle `bp->regview` cleanup if later initialization fails.

`__bnx2x_remove()` removes SAN MAC and DCB app TLVs, sends RMMOD if supported, closes/unregisters the netdevice, removes SR-IOV, powers PFs to D0 for cleanup/state/endian reset, disables MSI, powers PFs off, cancels rtnl reset work, releases VF resources, configures D3 wake during system poweroff, and when `remove_netdev` is true unmaps BARs, releases firmware or VF PCI resources, frees memory/netdev, releases PCI regions, and disables the device.

EEH callbacks detach the device on error, unload in a reduced path if running, mark the path EEH, disable PCI, request slot reset, re-enable/restores PCI state, wait for MCP shmem validity, send unload messages, free datapath resources, and reload during resume if the netdevice was running.

### Netdevice operations and filters

RX mode updates are deferred from `.ndo_set_rx_mode` into rtnl slow-path work when the device is open. The inner implementation holds `netif_addr_lock_bh()`, computes normal/promisc/allmulti mode, updates multicast and unicast filters for PFs, schedules VF-PF multicast work for VFs, suppresses RX for iSCSI-only storage personality, and either sends PF storm RX mode or asks PF via VF-PF channel.

Multicast handling uses page-sized groups of `bnx2x_mcast_list_elem_group`; E1x deletes/re-adds multicast filters, newer chips use SET or DEL. UC list handling deletes previous UC-list MACs then adds current UC addresses and commits pending ramrods. VLAN bookkeeping uses `bp->vlan_reg`, `bp->vlan_cnt`, `bp->vlan_credit`, and per-entry `hw` state. If VLAN programming cannot keep up, the code toggles `bp->accept_any_vlan` and optionally refreshes RX mode.

Feature checks disable GSO for very large GSO packets whose MAC length would exceed firmware limits, then delegate VLAN and VXLAN feature filtering.

### Firmware and init objects

Firmware loading selects chip-specific current and v15 filenames, requests firmware, sets expected FW version fields and capabilities, validates section bounds, validates init-op offsets, checks version bytes, allocates/copies endian-converted init data/opcode/offset/IRO arrays, and stores direct pointers into firmware data for STORM firmware sections. On failure it releases all partially allocated resources. `bnx2x_func_sp_drv` exposes local hardware init/reset and firmware methods to the function-state object initialized by `bnx2x__init_func_obj()`.

### CNIC path

CNIC registration loads CNIC resources if needed, allocates a page-sized KWQ shadow, initializes producer/consumer/last pointers and pending counters, stores opaque CNIC data, sets driver state/IRQ/IRO metadata, publishes `bp->cnic_ops` with RCU, and schedules management-version update. Unregister clears `cnic_ops` under `cnic_mutex`, waits for RCU readers, disables CNIC, and frees KWQ.

`bnx2x_cnic_sp_queue()` copies CNIC KWQEs into the driver KWQ ring under `spq_lock`, rejects work during parity recovery except NIC-loading recovery, and calls `bnx2x_cnic_sp_post()` when credits allow. `bnx2x_cnic_sp_post()` returns completed count to `cnic_spq_pending`, validates iSCSI ETH contexts before client setup ramrods, enforces separate L2/common/L5 SPQ credit limits, moves KWQEs into the SPQ, advances ring pointers, and updates the SP producer.

`bnx2x_drv_ctl()` handles CNIC control operations: ILT writes, L5 and L2 credit returns, iSCSI L2 start/stop including MAC object setup and RX mode ramrods, E3 ULP capability registration/unregistration in shmem2, optional FCoE capabilities copy into NCSI OEM scratch, and storage-only OS-driver-state transitions.

`bnx2x_get_fc_npiv()` reads an FC-NPIV table address from shmem2, reads the NVRAM table, converts the entry count from BE32, validates count against `MAX_NUMBER_NPIV`, and copies WWPN/WWNN data to the CNIC table.

### PTP and hardware timestamping

PTP uses NIG registers, function-state timesync ramrods, kernel `cyclecounter`/`timecounter`, and `ptp_clock_info`. `bnx2x_register_phc()` registers a PHC with adjfine/adjtime/gettime/settime callbacks and no ancillary feature support.

`bnx2x_ptp_adjfine()` converts scaled ppm to ppb, chooses add/sub drift direction, clamps or searches for the best `(value, period)` workaround pair while skipping unsupported values divisible by 8, and sends a `BNX2X_F_CMD_SET_TIMESYNC` ramrod. `adjtime`, `gettime`, and `settime` operate on `bp->timecounter` and require the netdevice to be running.

`bnx2x_configure_ptp()` resets LLH/TLLH PTP detection masks, disables PTP-to-host until ioctl configuration, enables PTP, starts the free-running counter via DMAE, resets drift with a timesync ramrod, and clears old RX/TX timestamp sequence IDs. `bnx2x_init_ptp()` runs this load-time setup, initializes TX timestamp work, and initializes the cyclecounter/timecounter only once across reloads.

`bnx2x_hwtstamp_set()` validates the interface is up and only supports `HWTSTAMP_TX_ON`/`OFF`, stores `bp->tx_type` and `bp->rx_filter`, then calls `bnx2x_configure_ptp_filters()`. Filter setup normalizes unsupported RX filters to `NONE`, maps PTP v1/v2 L2/L4/event filters to NIG mask/rule constants, enables PTP packet delivery to firmware on all Ethernet queues, and enables LLH PTP-to-host. TX timestamp completion polls a valid bit in the TX timestamp sequence register with exponential sleeps, stamps `bp->ptp_tx_skb` if successful, increments `ptp_skip_tx_ts` otherwise, frees the skb, and clears the pointer.

## State and Data Dependencies

- Device state: `bp->state`, `bp->recovery_state`, `bp->nic_stopped`, `bp->flags`, `bp->sp_state`, `bp->sp_rtnl_state`, `bp->is_leader`, `bp->force_link_down`, `bp->rx_mode`, `bp->accept_any_vlan`, `bp->wol`.
- Hardware identity/configuration: `bp->common.chip_id`, `chip_port_mode`, `shmem_base`, `shmem2_base`, `mf_cfg_base`, `bc_ver`, `hw_config`, `flash_size`, `pf_num`, `pfid`, `igu_*`, `base_fw_ndsb`, `db_size`.
- Link/MF/storage config: `bp->link_params`, `bp->link_vars`, `bp->port.supported`, `bp->port.advertising`, `bp->mf_mode`, `bp->mf_sub_mode`, `bp->mf_ov`, `bp->mf_config`, `bp->mf_ext_config`, `bp->path_has_ovlan`, `bp->fip_mac`, `bp->cnic_eth_dev.iscsi_mac`.
- Queue/resource state: fastpath arrays, queue objects, `bp->vlan_reg`, `bp->vlan_cnt`, `bp->vlan_credit`, `bp->cnic_kwq_*`, `bp->cnic_spq_pending`, `bp->cnic_kwq_pending`, `cq_spq_left`, `eq_spq_left`, `qm_cid_count`, `max_cos`, `min_msix_vec_cnt`.
- Firmware/init state: `bp->firmware`, `fw_major/minor/rev/eng`, `fw_cap`, `init_data`, `init_ops`, `init_ops_offsets`, `iro_arr`, STORM firmware section pointers.
- PTP state: `bp->ptp_clock`, `bp->ptp_clock_info`, `bp->ptp_task`, `bp->ptp_tx_skb`, `bp->cyclecounter`, `bp->timecounter`, `bp->timecounter_init_done`, `bp->hwtstamp_ioctl_called`, `bp->tx_type`, `bp->rx_filter`, `TX_TIMESTAMPING_EN`.
- Global/module state: `bnx2x_wq`, `bnx2x_iov_wq`, `bnx2x_prev_list`, `bnx2x_prev_sem`, module parameters such as `disable_tpa`, `dropless_fc`, `mrrs`, `debug`, `int_mode`.

## External Dependencies

- Linux networking core: netdevice ops, rtnl locking, carrier/device attach/detach, VLAN/GSO/VXLAN feature helpers, address lists, MDIO MII ioctl support, `alloc_etherdev_mqs()`, `register_netdev()`, `unregister_netdev()`.
- PCI core: probe/remove/shutdown, MSI-X capability/config reads, BAR resource/ioremap handling, DMA mask setup, VPD parsing, EEH/AER error handlers, PCI power management, FLR/pending transaction helpers.
- Firmware loader: `request_firmware()`, `release_firmware()`, firmware blob layout structs and big-endian encoded sections.
- PTP/timekeeping: `ptp_clock_register()`, `ptp_clock_unregister()`, `cyclecounter`, `timecounter`, `skb_hwtstamps()`, `skb_tstamp_tx()`.
- CNIC interface: `struct cnic_eth_dev`, `struct cnic_ops`, `drv_ctl_info`, KWQE/SPE formats, iSCSI/FCoE capability and NPIV structs.
- Driver-internal code outside this chunk: queue setup/stop/load/unload, slow-path object operations, MCP mailbox commands, link/PHY/DCBX/AFEX/SRIOV/VF-PF helpers, DMAE helpers, statistics, interrupt setup, memory allocation/free helpers, and hardware register macros.

## Risks and Edge Cases

- Cleanup proceeds through many hardware operations even after intermediate failures unless `BNX2X_STOP_ON_ERROR` is enabled. This preserves unload progress but may hide partial cleanup failures until later reset/reload paths.
- `bnx2x_process_kill()` returns immediately on IGU pending-write failure after gates are closed, without reopening gates in that path. Caller treats it as recovery failure, but hardware may remain gated until power cycle or later recovery.
- Previous-unload flow has several best-effort branches: BRB drain timeout logs and continues, uncommon unload may defer probe with `-EPROBE_DEFER`, and UNDI handling manually advances producers while assuming old firmware layout.
- `bnx2x_register_cnic()` sets `bp->cnic_enabled = true` before allocating `cnic_kwq`; an allocation failure returns `-ENOMEM` with `cnic_enabled` left true. Callers may rely on later cleanup paths to tolerate this partial registration state.
- Firmware validation checks section bounds but uses `offset + len > firmware->size` with `u32` arithmetic; overflow behavior depends on the input type and could be relevant for malformed firmware blobs.
- `bnx2x_hwtstamp_set()` accepts `HWTSTAMP_TX_OFF`, but `bnx2x_configure_ptp_filters()` has no explicit `HWTSTAMP_TX_OFF` case and does not clear `TX_TIMESTAMPING_EN` in this chunk. Cross-chunk TX path behavior determines whether stale TX timestamping can persist.
- PTP TX timestamp work assumes `bp->ptp_tx_skb` remains valid until the work finishes. `bnx2x_stop_ptp()` cancels work and frees pending skb during unload, but cross-chunk TX scheduling must serialize assignment/scheduling carefully.
- VLAN add does not check for duplicate VLAN entries in this chunk; duplicate list entries could consume credits and cause repeated hardware operations unless prevented by upper layers.
- `bnx2x_vlan_rx_kill_vid()` compares only VID and ignores `proto`, so behavior for multiple VLAN protocols relies on the netdev registration using CTAG operations and upper-layer expectations.
- Many hardware-info paths assume MCP/shmem contents are valid after `bnx2x_init_shmem()`. In no-MCP or partially valid shmem cases, later feature flags and storage configuration can be degraded or randomized.
- `bnx2x_prev_list` is global and keyed by bus/slot/path, not PCI domain, which may be ambiguous on systems with multiple PCI domains unless constrained elsewhere.

## Unresolved Cross-Chunk References

- `bnx2x_nic_load()`, `bnx2x_nic_unload()`, queue stop/setup, interrupt setup/teardown, NAPI allocation/free, and fastpath TX/RX paths are outside this chunk and are required to verify ordering around cleanup, PTP skb ownership, and recovery reload.
- Slow-path object APIs such as `bnx2x_func_state_change()`, `bnx2x_queue_state_change()`, `bnx2x_set_mac_one()`, `bnx2x_config_mcast()`, `bnx2x_set_storm_rx_mode()`, and `bnx2x_wait_sp_comp()` are referenced heavily but defined elsewhere; their completion semantics drive most unload/filter timeout behavior.
- MCP mailbox helpers and reset-state helpers partially precede this chunk (`bnx2x_fw_command()`, `bnx2x_send_unload_req()`, `bnx2x_send_unload_done()`, reset-in-progress/global helpers). Their exact shared-memory side effects are needed for full recovery reasoning.
- Link/PHY/DCBX/AFEX helpers are called for hardware discovery and periodic work but defined outside the chunk; supported/adverts/requested link behavior depends on those implementations and macro definitions.
- SR-IOV/VF-PF helpers are referenced for cleanup, VF acquire/release, VLAN/RX-mode/multicast requests, and VF configuration netdev ops; this chunk only shows call sites.
- CNIC external driver behavior is represented by `cnic_ops->cnic_ctl()` and CNIC-provided KWQEs/control commands. Correctness depends on CNIC respecting credit and registration contracts.
- Firmware blob struct definitions, register constants, chip macros, and board-info tables are outside this line range; this report infers behavior from call sites and names in this chunk.

