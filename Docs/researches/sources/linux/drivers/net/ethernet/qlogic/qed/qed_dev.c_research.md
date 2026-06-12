# Research: sources/linux/drivers/net/ethernet/qlogic/qed/qed_dev.c

## Purpose
`qed_dev.c` is the central device lifecycle and hardware resource implementation for the QLogic/Marvell `qed` core driver. It prepares PF/VF hardware functions, discovers chip and management-firmware configuration, allocates driver resources, initializes and stops hardware, manages queue-manager parameters, tracks LLH classification filters, implements doorbell recovery, exposes firmware-relative resource ID helpers, and applies coalescing and bandwidth controls.

## Important APIs/Data Structures
- Device lifecycle APIs: `qed_init_dp`, `qed_init_struct`, `qed_resc_alloc`, `qed_resc_setup`, `qed_resc_free`, `qed_hw_prepare`, `qed_hw_init`, `qed_hw_stop`, `qed_hw_stop_fastpath`, `qed_hw_start_fastpath`, and `qed_hw_remove`.
- Resource translation helpers: `qed_fw_l2_queue`, `qed_fw_vport`, `qed_fw_rss_eng`, `qed_hw_get_resc_name`, `qed_get_hsi_def_val`, and `qed_device_num_ports`.
- LLH APIs: `qed_llh_get_num_ppfid`, `qed_llh_set_ppfid_affinity`, `qed_llh_set_roce_affinity`, MAC/protocol add/remove helpers, TCP source/destination convenience wrappers, and `qed_llh_clear_all_filters`.
- Doorbell recovery: `struct qed_db_recovery_entry` records doorbell address, data pointer, width, address space, and hwfn index; `qed_db_recovery_add`, `qed_db_recovery_del`, and `qed_db_recovery_execute` maintain and replay entries.
- LLH shadow state: `struct qed_llh_info`, `struct qed_llh_filter_info`, `union qed_llh_filter`, and per-PPFID filter arrays track reference-counted hardware filters.
- Queue-manager state is built around `struct qed_qm_info`, physical queue flags such as `PQ_FLAGS_MCOS`, `PQ_FLAGS_OFLD`, `PQ_FLAGS_ACK`, `PQ_FLAGS_OOO`, and indices returned by `qed_get_cm_pq_idx*`.

## Control Flow
- Early setup calls `qed_init_struct` to attach every hwfn to `cdev`, assign `my_id`, initialize DMAE mutexes, mark hwfn 0 active, and set a default cache alignment.
- `qed_hw_prepare` initializes the leading hwfn first, reads device ID and CMT mode, then optionally splits BAR0/BAR1 for a second hwfn. `qed_hw_prepare_single` sets BAR views, validates chip access, reads function IDs, allocates PTTs, initializes MCP command state, gathers hardware/NVM/resource data, initiates PF FLR, populates NVM shadows, and allocates init runtime arrays.
- `qed_resc_alloc` allocates per-hwfn software resources after hardware discovery: doorbell recovery, context manager, QM tables, ILT context tables, SPQ, interrupts, IOV, EQ/ConSQ, L2/LL2, personality-specific storage or RDMA state, DMAE, DCBX, and debug user data. `qed_resc_setup` then initializes the allocated managers and registers the common async EQ callback.
- `qed_hw_init` negotiates load with MCP, performs final cleanup when needed, enables PF bus-mastering, allocates firmware overlay memory, runs engine/port/PF init phases according to the MFW load code, starts the PF when requested, sends load-done and follow-up MCP mailbox updates, and records `hw_init_done`.
- `qed_hw_stop` reverses runtime state by unloading through MCP, syncing slowpath IRQs, stopping the PF in firmware, gating traffic, disabling protocol searchers, stopping timers, disabling attentions and PF hardware blocks, removing the primary LLH MAC filter, and clearing PFID master enable after all hwfns stop.
- QM setup derives PQ/vport/RL counts from personality and resources, initializes port/vport/PQ arrays, enforces resource limits, supports runtime QM reconfiguration, and provides PQ lookup helpers for L2, RDMA, FCoE, iSCSI, NVMETCP, VFs, and multi-TC paths.
- LLH filter add/remove flows update the shadow refcount first and program NIG registers only when the refcount transitions between zero and one.

## Dependencies
- Includes and calls core `qed` subsystems: context manager, DCBX, FCoE, iSCSI, NVMETCP, RDMA, LL2/L2, MCP, SPQ, SR-IOV, interrupts, hardware register access, init-ops, and VF support.
- Depends on Linux PCI, DMA mapping, mutex/spinlock, delays, Ethernet helpers, and QED public chain/interface headers.
- Uses many firmware/HW contract macros and structs from HSI headers, including GRC/GTT addresses, storm context offsets, resource IDs, init phases, MFW mailbox codes, and NVM configuration layouts.
- Calls FCoE hooks from `qed_fcoe.h` only when the discovered personality is `QED_PCI_FCOE`.

## Integration Points
- It is the backend for declarations in `qed_dev_api.h`; upper driver layers call these APIs during probe, load, unload, interrupt setup, queue configuration, and recovery.
- Protocol modules integrate through personality checks. FCoE, iSCSI, NVMETCP, and RDMA receive allocation/setup/free calls from the shared device lifecycle.
- MCP integration is central: the file reads NVM and shared memory, negotiates load/unload, requests resource allocation, updates driver state, sends DCBX/OEM/version notifications, and reads link/bandwidth defaults.
- LLH filter APIs are consumed by protocol and networking paths that need MAC or protocol steering across multi-function modes.
- Doorbell recovery is shared by slowpath, L2, RDMA, and other doorbelling entities that register their last doorbell payloads for replay after doorbell drop/recovery events.

## Risks
- Initialization has many staged resources and error paths; missing an unwind step can leak DMA memory, PTTs, interrupt chains, protocol state, or MCP/NVM shadows.
- Resource sizing depends on firmware responses with fallback defaults. Incorrect resource starts, PQ alignment, or ILT limits can produce invalid firmware IDs or hardware access outside the assigned PF range.
- LLH shadow and hardware state must stay synchronized; early returns, refcount bugs, or missing cleanup can leave stale packet classification filters.
- Doorbell recovery stores caller-owned `db_data` pointers and later dereferences them; lifetime bugs in registrants can become invalid memory reads during recovery.
- Hardware stop continues after some firmware errors to prevent device access, so callers must inspect returned errors even when most teardown actions have run.
- CMT mode changes BAR slicing, engine affinity, MSI support, doorbell hwfn mapping, and bandwidth/WFQ support; single-engine assumptions are risky.

## Test/Build Signals
- Build with combinations that enable `CONFIG_QED_FCOE`, `CONFIG_QED_LL2`, `CONFIG_QED_RDMA`, SR-IOV, PF, and VF paths to catch conditional references and callback signature drift.
- Probe/remove tests should exercise `qed_hw_prepare`, `qed_resc_alloc`, `qed_resc_setup`, `qed_hw_init`, `qed_hw_stop`, `qed_resc_free`, and `qed_hw_remove` on PF and VF devices.
- Recovery tests should register doorbell entries, trigger `qed_db_recovery_execute`, and verify 32-bit/64-bit doorbells replay only within the doorbell BAR.
- Multi-function and CMT tests should validate LLH affinity, PPFID bitmap handling, primary MAC filter add/remove, and RoCE/iWARP affinity decisions.
- Queue and bandwidth tests should validate resource translations, coalescing limits up to `0x1ff`, WFQ validation, PF min/max bandwidth, and QM reconfiguration on link changes.
