# Research: sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_device.c

## Purpose

This file is the AMD KFD device lifecycle bridge between amdgpu/KGD and the compute runtime. It probes supported ASICs, builds `struct kfd_dev` and per-partition `struct kfd_node` objects, initializes shared GTT, doorbells, CWSR trap handlers, interrupt routing, queue managers, topology, and handles suspend, reset, eviction, VM fault fast paths, and teardown.

## Important APIs/Data Structures

- `kgd2kfd_probe`, `kgd2kfd_device_init`, and `kgd2kfd_device_exit` are the main device creation, bring-up, and destruction entry points used by amdgpu.
- `struct kfd_dev` owns amdgpu linkage, device info, shared resources, GTT suballocator state, doorbell state, node array, firmware versions, and global compute activity.
- `struct kfd_node` represents a KFD-visible GPU partition or XCP node and owns the DQM, interrupt state, VMID range, local memory info, GWS allocation, SMI clients, and interrupt bitmap.
- `kfd_gtt_sa_allocate` and `kfd_gtt_sa_free` implement a bitmap-backed suballocator over a single GTT allocation for MQDs, packets, fences, HPD, and kernel queues.
- Reset and power-management entry points include `kgd2kfd_pre_reset`, `kgd2kfd_post_reset`, `kgd2kfd_suspend`, `kgd2kfd_resume`, `kgd2kfd_suspend_process`, and `kgd2kfd_resume_process`.

## Control Flow

- Probe chooses a `kfd2kgd_calls` table and `gfx_target_version` from ASIC type or GC IP version. Unsupported devices return `NULL` before any KFD state is exposed.
- Device initialization records firmware and shared-resource data, validates atomics requirements, computes VMID ranges, allocates a large GTT backing object, initializes the GTT suballocator and doorbells, selects CWSR ISA, then creates one `kfd_node` per XCP partition.
- Each node setup initializes interrupts, creates the device queue manager, optionally allocates GWS, starts scheduling through `kfd_resume`, registers topology, and initializes SMI bookkeeping.
- Interrupts from amdgpu enter `kgd2kfd_interrupt`, are matched against each node's interrupt class and bitmap, copied into the KFD IH ring, then processed asynchronously by the interrupt workqueue.
- Reset and suspend paths first stop or evict process queues, signal reset events, restart DQMs after reset, clear ECC flags, and emit SMI reset state transitions.

## Dependencies

- amdgpu/KGD callbacks are central: firmware lookup, kernel memory allocation, atomics support, GWS allocation, queue register programming, SDMA counts, VM context operations, and GPU reset.
- KFD subsystems used here include interrupts, topology, SMI events, SVM, process management, migration, doorbells, and the device queue manager.
- CWSR trap blobs from `cwsr_trap_handler.h` are selected by GC IP version and guarded by `BUILD_BUG_ON` size checks.
- Linux facilities include PCI helpers, bitmap allocation, mutexes, SRCU process iteration, delayed work, DMA fences, and reset-domain synchronization.

## Integration Points

- amdgpu calls these `kgd2kfd_*` functions during device discovery, reset, suspend/resume, VM eviction, page fault handling, scheduler halt/start, and device removal.
- `device_queue_manager_init` is invoked per node, so all queue scheduling behavior depends on device info and VMID/resource setup performed in this file.
- Doorbell and GTT suballocator setup here backs queue creation, kernel queues, packet manager buffers, and fence memory used later by the DQM.
- Topology and SMI integration make each initialized node visible to userspace and telemetry clients.
- VM fault fast path coordinates with `kfd_signal_vm_fault_event` and process debug state to suppress duplicate page fault interrupts unless debugger behavior requires normal delivery.

## Risks

- ASIC/IP version switch tables are high risk because a missing or wrong `kfd2kgd_calls`, event interrupt class, SDMA queue count, or CWSR blob can disable KFD or misprogram hardware.
- Multi-node VMID partitioning has special CPX and GFX12.1 exceptions; changes to VMID ranges or XCP layout must keep those calculations consistent.
- GTT suballocator correctness depends on contiguous bitmap allocation and matching free ranges. Leaks or double frees affect unrelated KFD objects sharing the same backing store.
- `kfd_locked` and per-device locks gate process creation during reset, suspend, and partition switching. Reference-count imbalance can wedge process admission.
- Several TODOs explicitly route ECC/throttle events to node 0 only, which is imprecise on multi-node hardware.

## Test/Build Signals

- Build coverage requires this file to compile across CIK, VI, GFX9, GFX10, GFX11, GFX12, and GFX12.1 configurations and match all referenced `kfd2kgd_calls`.
- Boot/runtime logs such as "Allocated ... bytes on gart", "Total number of KFD nodes", and "added device" indicate successful initialization.
- Reset testing should exercise `kgd2kfd_pre_reset` and `kgd2kfd_post_reset`, with reset events delivered and DQMs restarted for all nodes.
- Queue workloads should validate GTT suballocation pressure, CWSR selection, SDMA engine counts, topology registration, and process eviction/restore behavior.
- Debugfs HWS hang injection is a targeted signal for reset and DQM integration when HWS is enabled.
