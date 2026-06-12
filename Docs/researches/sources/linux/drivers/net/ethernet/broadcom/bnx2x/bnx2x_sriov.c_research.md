# Research: sources/linux/drivers/net/ethernet/broadcom/bnx2x/bnx2x_sriov.c

## Purpose

`bnx2x_sriov.c` is the PF-side SR-IOV implementation for the bnx2x Ethernet driver, plus a few VF-side allocation/bulletin helpers. It owns VF discovery, VF database allocation, VF queue/resource lifecycle, FLR cleanup, VF mailbox work scheduling, sysfs/netdev VF controls, bulletin-board propagation, and SR-IOV enable/disable operations. It converts high-level VF operations into bnx2x slowpath objects, queue ramrods, classification ramrods, IGU/DORQ/PGLUE register programming, and DMAE-visible VF resources.

## Important APIs/Data Structures

- `bnx2x_iov_init_one()`, `bnx2x_iov_alloc_mem()`, `bnx2x_iov_nic_init()`, `bnx2x_iov_init_ilt()`, and `bnx2x_iov_remove_one()` form the PF SR-IOV setup/teardown surface.
- `bnx2x_enable_sriov()`, `bnx2x_disable_sriov()`, and `bnx2x_sriov_configure()` implement requested VF count changes and Linux PCI SR-IOV enablement.
- `bnx2x_vf_acquire()`, `bnx2x_vf_init()`, `bnx2x_vf_close()`, `bnx2x_vf_free()`, and `bnx2x_vf_release()` are the core PF-side VF lifecycle APIs consumed by mailbox handling in `bnx2x_vfpf.c`.
- `bnx2x_vf_queue_setup()`, `bnx2x_vf_queue_teardown()`, `bnx2x_vfop_qctor_prep()`, `bnx2x_vf_mac_vlan_config_list()`, `bnx2x_vf_mcast()`, `bnx2x_vf_rxmode()`, `bnx2x_vf_rss_update()`, and `bnx2x_vf_tpa_update()` translate VF requests into slowpath queue/filter/RSS/TPA operations.
- `bnx2x_iov_adjust_stats_req()` appends enabled, non-malicious VF queue statistics queries to the PF firmware statistics request.
- `bnx2x_vf_handle_flr_event()`, `bnx2x_vf_flr_clnup()`, `bnx2x_vf_flr()`, and `bnx2x_vf_flr_clnup_hw()` implement VF FLR cleanup and MCP acknowledgement.
- `bnx2x_set_vf_mac()`, `bnx2x_set_vf_vlan()`, `bnx2x_set_vf_spoofchk()`, `bnx2x_set_vf_link_state()`, and `bnx2x_get_vf_config()` are PF administrative controls exposed through the netdev SR-IOV interface.
- The code manipulates `struct bnx2x_virtf`, `struct bnx2x_vf_queue`, `struct bnx2x_vf_queue_construct_params`, `struct bnx2x_vfdb`, `struct pf_vf_bulletin_content`, queue slowpath objects, VLAN/MAC/mcast/RSS objects, and DMA bookkeeping structures declared in `bnx2x_sriov.h`.

## Control Flow

SR-IOV initialization starts in `bnx2x_iov_init_one()`, which rejects VF devices, unsupported chips, non-SRIOV PCI functions, disabled module configuration, non-MSIX modes, missing ARI, and IGU backward-compatible mode. It allocates `bp->vfdb`, reads PCI SR-IOV capability fields, initializes each `bnx2x_virtf`, reads IGU CAM data to discover VF status blocks, allocates the shared VF queue array, and initializes event/bulletin mutexes. Later `bnx2x_iov_alloc_mem()` allocates VF contexts, VF slowpath DMA memory, PF-owned mailbox buffers, and local bulletin boards.

When the NIC loads, `bnx2x_iov_nic_init()` initializes per-VF static resources, credit pools, placeholder multicast objects, mailbox DMA pointers, and mailbox enablement. It then fills VF BDF/BAR information. `bnx2x_enable_sriov()` redistributes IGU status blocks across the requested VFs, rewrites IGU mapping memory and VF MSI-X vector counts, assigns slices of the shared queue array to each VF, enables PF Tx switching, and calls `pci_enable_sriov()`.

The VF resource lifecycle is stateful. `bnx2x_vf_acquire()` accepts a resource request only in `VF_FREE`, `VF_RESET`, or compatible reacquire cases, clamps zero queue counts to the maximum available, initializes VF queue CIDs/contexts/slowpath objects, and moves the VF to `VF_ACQUIRED`. `bnx2x_vf_init()` initializes VF status blocks, waits for FLR quiescence, initializes the FW function, enables access/traffic, writes the queue permission table, marks `VF_ENABLED`, and posts a bulletin. `bnx2x_vf_close()` tears down queues, disables IGU and queue permissions, and uses `bnx2x_stats_safe_exec()` to move the VF back to `VF_ACQUIRED` after pending statistics are drained. `bnx2x_vf_free()` releases resources according to current state.

Queue setup is staged by `bnx2x_vfop_qctor_prep()` and `bnx2x_vf_queue_create()`. The prep routine enables host coalescing, assigns FW SB IDs, context pointers, statistics IDs, anti-spoofing, local switching/security flags, RX qzone/RSS engine fields, and TX leading RSS fields. Creation sends INIT and SETUP queue ramrods, then enables VF interrupts through IGU acknowledgement. Teardown clears leading-queue rxmode, VLAN/MAC/mcast filters, and sends HALT, TERMINATE, and CFC_DEL queue commands.

FLR flow is event-driven. `bnx2x_vf_handle_flr_event()` reads MCP disabled-VF bitmaps, marks matching VFs as `VF_RESET` and in cleanup stage, and invokes cleanup. Cleanup locks each VF channel as `CHANNEL_TLV_FLR`, clears filters and queues in driver-only mode, waits for DORQ and final cleanup, releases resources, clears malicious state, reopens the mailbox, unlocks, and acknowledges all MCP-reported bits to avoid repeated interrupts.

Administrative controls update both bulletin state and live hardware where possible. `bnx2x_set_vf_mac()` stores a forced MAC in the bulletin, posts it, and if the leading queue is active removes old MACs and installs the forced one under the VF channel lock. `bnx2x_set_vf_vlan()` stores host VLAN policy in the bulletin, optionally configures VLAN filters and queue default VLAN/silent removal on active VF queues, and adjusts accept-any-vlan. `bnx2x_set_vf_spoofchk()` toggles per-queue anti-spoof update ramrods.

## Dependencies

This file depends heavily on the bnx2x core headers for device state, register access, DMAE, queue state changes, slowpath object initialization, VLAN/MAC/mcast/RSS configuration, MCP shared memory, and link reporting. It includes `bnx2x.h`, `bnx2x_init.h`, `bnx2x_cmn.h`, `bnx2x_sp.h`, Linux CRC32, and VLAN headers. It relies on channel TLV and bulletin layouts from `bnx2x_vfpf.h` via `bnx2x_sriov.h`, and on stats synchronization from `bnx2x_stats.c` through `bnx2x_stats_safe_exec()`.

## Integration Points

- `bnx2x_vfpf.c` calls the core VF APIs and receives/sends mailbox messages using data structures initialized here.
- `bnx2x_stats.c` calls `bnx2x_iov_adjust_stats_req()` before posting stats ramrods so VF queue stats are included.
- Event ring handling enters through `bnx2x_iov_eq_sp_event()` for VF queue/filter/RSS completions, malicious VF indications, and VF FLR notifications.
- PF load/unload paths call the IOV init, memory, ILT, NIC init, and chip cleanup functions.
- Netdev SR-IOV operations call `bnx2x_get_vf_config()`, `bnx2x_set_vf_mac()`, `bnx2x_set_vf_vlan()`, `bnx2x_set_vf_spoofchk()`, and `bnx2x_set_vf_link_state()`.
- The delayed work handler `bnx2x_iov_task()` routes pending FLR and VF mailbox work.

## Risks

- State-machine correctness is critical: mailbox, FLR, admin controls, and statistics can touch the same VF. The per-VF `op_mutex`, `event_mutex`, `bulletin_mutex`, and stats-safe execution are essential to avoid races.
- VF/PF DMA addresses are guest-provided for stats, status blocks, mailbox, and bulletin data; incorrect validation or sequencing can cause DMA to stale or invalid guest memory.
- `bnx2x_iov_adjust_stats_req()` dynamically extends stats queries and must not overflow the firmware request array when many VFs/queues are enabled.
- FLR acknowledgement intentionally acknowledges all MCP-reported bits, even for unopened VFs, to avoid interrupt loops; mistakes here can leave VFs wedged or prematurely acknowledged.
- Forced MAC/VLAN policy relies on both bulletin updates and live filter/queue reprogramming; partial failures can desynchronize PF policy and VF-visible state.
- Register programming uses function pretend mode; failing to restore PF context after VF register accesses would corrupt later operations.

## Test/Build Signals

- Build coverage requires `CONFIG_BNX2X_SRIOV` enabled; otherwise most entry points are replaced by stubs from `bnx2x_sriov.h`.
- Useful runtime signals include successful `pci_enable_sriov()`, nonzero IGU CAM VF entries, valid VF mailbox acquire/init/setup/teardown sequences, successful FLR cleanup with MCP acknowledgement, and stable stats collection while VFs are enabled.
- Negative-path tests should cover unsupported interrupt modes, missing ARI, excessive VF counts, illegal VLANs, forced MAC mismatch, hypervisor VLAN rejecting guest VLAN filters, malicious VF stats suppression, and channel-down bulletin handling.
- No standalone unit tests are present in this file; validation is primarily kernel build plus hardware/virtualization runtime exercise.
