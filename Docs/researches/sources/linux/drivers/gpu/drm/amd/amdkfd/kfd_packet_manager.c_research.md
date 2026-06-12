# Research: sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_packet_manager.c

## Purpose
This file is the generic KFD packet-manager implementation for hardware scheduler PM4 submissions. It selects ASIC-specific packet builders, owns the HIQ-backed private kernel queue, constructs runlist indirect buffers, sends set-resources/runlist/query/unmap/dequeue-wait packets, and manages the temporary runlist IB allocation.

## Important APIs/Data Structures
- `pm_init()` selects `kfd_vi_pm_funcs`, `kfd_v9_pm_funcs`, or `kfd_aldebaran_pm_funcs` based on ASIC/GC version and creates a HIQ `kernel_queue`.
- `struct packet_manager` stores the DQM, private HIQ, lock, active runlist IB object, size, oversubscription state, and selected `packet_manager_funcs`.
- `pm_send_set_resources()`, `pm_send_runlist()`, `pm_send_query_status()`, `pm_send_unmap_queue()`, and `pm_config_dequeue_wait_counts()` are the public send paths.
- `pm_create_runlist_ib()` builds a MAP_PROCESS plus MAP_QUEUES sequence for each process and active queue.
- `pm_release_ib()` frees the active runlist IB.
- Debugfs helpers expose runlist contents and can submit a deliberately bad packet to hang HWS when configured.

## Control Flow
`pm_init()` binds the generic packet manager to one ASIC packet vtable and allocates the privileged HIQ. Most send functions then take `pm->lock`, acquire space from `pm->priv_queue`, ask the ASIC vtable to populate a packet, and either submit or roll back the kernel queue packet.

Runlist submission is more involved. `pm_create_runlist_ib()` first scans DQM process nodes for mixed XNACK mode, calls `pm_allocate_runlist_ib()` to size and allocate a GTT IB, and emits MAP_PROCESS and MAP_QUEUES packets for each active process and queue. It groups processes by XNACK mode when needed, detects process/queue/GWS/XNACK oversubscription in `pm_calc_rlib_size()`, appends a chained RUN_LIST packet inside the IB when oversubscribed, then `pm_send_runlist()` submits a separate RUN_LIST packet on the HIQ pointing at that IB. Failure after IB creation releases the IB.

## Dependencies
The file depends on `kfd_device_queue_manager.h` for DQM state and queue lists, `kfd_kernel_queue.h` for HIQ packet buffer management, and `kfd_priv.h` for packet-manager definitions, KFD device/process/queue types, and PM function vtables. It calls the KFD GTT suballocator for runlist IB storage and DQM helpers such as `get_cp_queues_num()` and `update_dqm_wait_times()`.

## Integration Points
DQM calls these APIs when programming scheduling resources, updating runlists, evicting/unmapping queues, waiting on fences, and tuning dequeue wait counts. ASIC-specific builders in `kfd_packet_manager_vi.c` and `kfd_packet_manager_v9.c` provide packet layout details through `packet_manager_funcs`. Debugfs routes runlist and HWS hang requests through `pm_debugfs_runlist()` and `pm_debugfs_hang_hws()`.

## Risks
Runlist sizing must stay consistent with every selected packet size; `inc_wptr()` warns on overflow but an undersized allocation can still cause failed runlist construction. Oversubscription logic mixes policy and performance warning behavior; incorrect process/queue counters in DQM can underallocate or over-warn. The XNACK grouping path rebuilds the list with a `goto`, so future changes must preserve the two-pass semantics. Locking is split between DQM callers and `pm->lock`; calling into the packet manager from unexpected contexts can deadlock with kernel queue or DQM locks. `pm_release_ib()` assumes only one active IB at a time via `pm->allocated`.

## Test/Build Signals
Build signals include successful compilation with all referenced vtables and kernel queue APIs. Runtime signals are successful HIQ creation at device init, set-resources submission, runlist updates under normal and oversubscribed workloads, unmap/query fence completion, and no `Runlist IB overflow` warnings. Useful stress cases include mixed XNACK processes, multiple GWS queues, more active queues than CP slots, debugfs runlist dumping, and fault injection for GTT or kernel queue packet allocation failure.
