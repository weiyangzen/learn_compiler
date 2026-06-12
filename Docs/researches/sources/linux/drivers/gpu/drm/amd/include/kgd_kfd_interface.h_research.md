# Research: sources/linux/drivers/gpu/drm/amd/include/kgd_kfd_interface.h

## Purpose
This header defines the private interface between the AMD kernel graphics driver side and AMD KFD. It describes shared GPU resources, queue scheduling policy, VM fault information, memory information, and the callback table KFD uses to ask the graphics driver to program hardware.

## Important APIs/Data Structures
Important data structures include `struct kfd_vm_fault_info` for fault address, VMID, memory-client ID, status, and protection bits; `struct kfd_local_mem_info` for local memory sizing and clock/width data; `struct kgd2kfd_shared_resources` for VMID, pipe, queue, doorbell, GPUVM, render-node, and MES availability; and `struct tile_config` for tiling metadata. Enums define preemption modes, memory pools, and scheduling policies. The central API is `struct kfd2kgd_calls`, a function-pointer table for queue loading/destroying/dumping, VMID/PASID mapping, interrupt setup, debug trap and watchpoint programming, TLB/page-table programming, CU occupancy queries, and HQD/SDMA doorbell details.

## Control Flow
The header itself has no implementation. The intended flow is provider/consumer based: the graphics driver populates `kfd2kgd_calls` and shared resource descriptions, while KFD calls those hooks during queue creation, preemption, debug setup, VM updates, and fault/debug handling. Scheduling policy decides whether hardware scheduling, no-oversubscription HWS, or manual no-HWS paths are used.

## Dependencies
It includes Linux type, bitmap, and DMA fence headers, plus AMDGPU IRQ and graphics headers. It forward-declares `struct pci_dev`, `struct amdgpu_device`, `struct kfd_dev`, and `struct kgd_mem`, so most fields can stay pointer-based without pulling in full definitions.

## Integration Points
This is a boundary contract between KFD compute scheduling and AMDGPU hardware management. It integrates with CP/HQD queue programming, SDMA queue programming, MES enablement, GPUVM page tables, PASID/VMID handling, doorbell aperture allocation, debug trap/watchpoint support, interrupt initialization, and compute occupancy reporting.

## Risks
The function-pointer table is version-sensitive: missing or incorrectly implemented callbacks can break queue management or debug/fault paths at runtime rather than compile time. Several callbacks are only meaningful in no-HWS or specific graphics-family modes, so callers must respect capability and scheduling-policy constraints. Doorbell ranges, VMID bitmaps, and queue bitmaps are hardware allocation contracts; bad values can corrupt queue routing or make queues invisible to KFD.

## Test/Build Signals
Build signals include successful compilation of both KFD and AMDGPU users against the callback signatures. Runtime signals should cover KFD queue creation/destruction, SDMA queues, preemption modes, VM fault reporting, debug trap/watchpoint operations, TLB/page-table updates, CU occupancy queries, and MES-enabled versus no-HWS scheduling paths.
