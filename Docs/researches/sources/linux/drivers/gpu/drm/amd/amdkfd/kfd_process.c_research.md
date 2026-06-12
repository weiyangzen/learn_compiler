# Research: sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_process.c

## Purpose
This file implements KFD process lifetime and per-process device management. It creates and looks up `kfd_process` objects, registers MMU notifiers, manages process sysfs/proc-style entries, tracks per-device PDDs, handles queue eviction/restore, initializes CWSR/trap state, drains interrupts, and cleans up GPU resources when an mm exits or the driver unloads.

## Important APIs/Data Structures
- Global process registry: `kfd_processes_table`, `kfd_processes_mutex`, and `kfd_processes_srcu`.
- Workqueues: `kfd_process_wq` for release cleanup and `kfd_restore_wq` for ordered restore work.
- Process creation/lookup: `kfd_create_process()`, `create_process()`, `kfd_lookup_process_by_pid()`, `kfd_lookup_process_by_mm()`, `kfd_lookup_process_by_pasid()`, and `kfd_lookup_process_by_id()`.
- Device binding: `kfd_create_process_device_data()`, `kfd_process_device_init_vm()`, `kfd_bind_process_to_device()`, and PDD lookup helpers.
- Cleanup: `kfd_process_notifier_release_internal()`, `kfd_cleanup_processes()`, `kfd_process_wq_release()`, and per-PDD BO/CWSR/IB destruction helpers.
- Runtime operations: `kfd_process_evict_queues()`, `kfd_process_restore_queues()`, suspend/resume helpers, interrupt drain helpers, and `kfd_send_exception_to_runtime()`.

## Control Flow
`kfd_create_process()` obtains an `mm` reference, flushes pending process cleanup, locks the process table, rejects creation when no GPU or KFD is locked, then returns an existing process or calls `create_process()`. `create_process()` initializes locks, work items, events, PQM, apertures, XNACK mode, SVM ranges, hash-table registration, and MMU notifier registration.

When an mm is released, the MMU notifier calls `kfd_process_notifier_release_internal()`. That removes the process from lookup, cancels eviction/restore work, dequeues queues from all devices, uninitializes PQM queues, disables debug/trap state, marks `mm` invalid, and drops the notifier reference. Final reference release queues `kfd_process_wq_release()`, which waits for GPU reset work, signals eviction fences, removes debugfs/sysfs, unmaps and frees BOs, finalizes SVM and events, destroys PDDs, and frees the process.

Per-device binding allocates PDD state, initializes qpd fields, doorbells, GPUVM/DRM handles, CWSR/IB memory where needed, sysfs stats/counters, and runtime PM tracking. Eviction and restore workers coordinate queue eviction, BO validation, restore backoff, and fence signaling.

## Dependencies
The file depends on Linux scheduler/mm/MMU notifier/workqueue/sysfs/file/runtime PM APIs, AMDGPU GPUVM/reset interfaces, KFD queue manager APIs from `kfd_priv.h`, DQM operations, SVM, SMI events, and KFD debug support.

## Integration Points
Character device open/ioctl paths use process creation and lookup. PQM and DQM rely on process/PDD/qpd state for queue creation and teardown. Packet and MQD managers consume qpd fields such as page-table base, CWSR TBA/TMA, GDS/GWS/OAC, and debug flags. Sysfs/debugfs expose process, queue, VRAM, SDMA, eviction, CU occupancy, and SVM counters. CRIU restore paths use process/PDD lookup by GPU ID.

## Risks
Lifetime is race-prone: process lookup uses SRCU, MMU notifier callbacks can race driver unload, and cleanup is split between notifier release and workqueue final release. Queue teardown must complete before process memory can disappear. Sysfs kobject cleanup order must match queue/PDD destruction. SDMA activity reads user memory outside DQM locks, with a two-pass reconciliation to avoid deleted queues. XNACK mode selection and debug trap state are hardware-policy-sensitive. Restore is ordered to avoid memory-pressure livelock.

## Test/Build Signals
Build coverage requires all referenced AMDGPU/KFD interfaces. Runtime signals include repeated open/close and exec of `/dev/kfd`, process exit under active queues, GPU reset during process teardown, queue eviction/restore under memory pressure, SVM fault counters, sysfs/proc entries appearing and disappearing, debugger attach/detach, CWSR initialization on APU and dGPU, CRIU restore by GPU ID, and driver unload with live processes.
