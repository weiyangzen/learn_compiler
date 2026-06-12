# Research: sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_priv.h

## Purpose
This is the central private KFD header for the AMDGPU KFD driver. It defines driver-wide constants, core device/process/queue data structures, CRIU private formats, packet-manager interfaces, process queue manager prototypes, event/topology/doorbell APIs, and many cross-module helpers.

## Important APIs/Data Structures
- Device structures: `struct kfd_dev`, `struct kfd_node`, `struct kfd_device_info`, `struct kfd_mem_obj`, and `struct kfd_vmid_info`.
- Queue structures: `struct queue_properties`, `struct queue`, `struct scheduling_resources`, `struct process_queue_manager`, `struct process_queue_node`, `struct qcm_process_device`, and `enum KFD_MQD_TYPE`.
- Process structures: `struct kfd_process_device`, `struct svm_range_list`, and `struct kfd_process`.
- Packet manager structures: `struct packet_manager`, `struct packet_manager_funcs`, `enum kfd_unmap_queues_filter`, and `enum kfd_config_dequeue_wait_counts_cmd`.
- CRIU data: `KFD_CRIU_PRIV_VERSION`, `struct kfd_criu_*_priv_data`, and queue checkpoint/restore prototypes.
- Public internal APIs cover process lifetime, queue operations, doorbells, topology, interrupts, CWSR, events, TLB flushing, debugfs, and cgroup permission checks.

## Control Flow
The header does not execute control flow, but it defines the contracts used by the implementation files. Queue creation flows through `pqm_create_queue()`, `init_queue()`, DQM operations, MQD manager callbacks, and packet-manager runlist updates using the structures declared here. Process lifetime flows through `kfd_create_process()`, per-device binding, eviction/restore, and mmu-notifier cleanup. Packet submissions flow through `pm_send_*()` APIs and the ASIC-specific `packet_manager_funcs` vtable.

## Dependencies
This header pulls in Linux core facilities such as hash tables, MMU notifiers, mutexes, atomics, workqueues, IDR, kfifo, kref, sysfs, device cgroups, DRM file/device/ioctl types, the KGD-KFD interface, and AMDGPU internals. It also depends on UAPI KFD ioctl definitions and `amd_shared.h`.

## Integration Points
Almost every KFD source file includes this header. The files in this work item use it for queue/process definitions (`kfd_queue.c`, `kfd_process_queue_manager.c`, `kfd_process.c`), packet manager contracts (`kfd_packet_manager*.c`), and MQD manager entry points (`kfd_mqd_manager_vi.c`). It also forms the internal ABI between KFD and AMDGPU/KGD callbacks.

## Risks
Because it is a high fan-out private header, changes can cause wide rebuilds and subtle behavior shifts. Structure layout affects multiple subsystems, including CRIU private data formats, sysfs/debugfs objects, queue lifetime, and GPUVM state. `QUEUE_IS_ACTIVE()` encodes scheduling behavior used by MQD updates. CRIU structure changes require bumping `KFD_CRIU_PRIV_VERSION`. Inline TLB and cgroup helpers depend on device assumptions. Include dependencies on AMDGPU internals make this header sensitive to cross-driver refactors.

## Test/Build Signals
The primary build signal is a full amdkfd build, since this header is broadly included. Focused runtime signals include process creation/destruction, queue create/update/destroy, event handling, CRIU checkpoint/restore, SVM operations, doorbell mmap, debugfs/sysfs visibility, TLB flush after unmap, and packet-manager runlist updates. Static ABI review should check CRIU format changes, queue/property field additions, and vtable changes across all implementations.
