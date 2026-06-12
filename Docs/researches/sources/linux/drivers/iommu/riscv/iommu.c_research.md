# Research: sources/linux/drivers/iommu/riscv/iommu.c

## Purpose
`iommu.c` is the shared RISC-V IOMMU implementation. It manages command and fault queues, the device-directory table, device contexts, IOTLB invalidation, generic RISC-V page-table domains, identity/blocking domains, fault reporting, sysfs/core registration, and shared init/remove/disable entry points used by PCI and platform front-ends.

## Important APIs/Data Structures
- `struct riscv_iommu_queue` and `struct riscv_iommu_device` are defined in `iommu.h` and operated here.
- `struct riscv_iommu_info` is per-managed-device private state storing the current paging domain.
- `struct riscv_iommu_bond` links attached devices to paging domains so IOTLB invalidations can be sent once per IOMMU per PSCID.
- `struct riscv_iommu_domain` is the paging-domain object implied by `iommu_domain_to_riscv()`, with generic RISC-V page-table state, PSCID, bond list, and locking.
- Public shared entry points are `riscv_iommu_init()`, `riscv_iommu_remove()`, and `riscv_iommu_disable()`.
- `riscv_iommu_ops` exposes `domain_alloc_paging`, identity/blocking/release domains, `probe_device`, `release_device`, `device_group`, and OF xlate to the generic IOMMU core.

## Control Flow
Initialization starts with queue metadata setup, `riscv_iommu_init_check()` validation, device-directory allocation, command/fault queue allocation, queue enablement, DDTP mode selection, sysfs registration, optional ACPI RIMT registration, and `iommu_device_register()`. The init check ensures the previous kernel did not leave translation active except for kdump recovery, aligns hardware endianness with CPU endianness if supported, and programs interrupt vector distribution.

Queue flow allocates hardware rings using WARL base-register discovery, enables threaded IRQ handlers, and uses atomic producer/head/tail state for submission and completion. Command sync sends IOFENCE and waits for completion or queue errors. Fault queue processing drains `struct riscv_iommu_fq_record` entries and currently warns with cause, DID, and fault values.

Device probing validates firmware IDs, retrieves the managing IOMMU, rejects fail-over bare mode, allocates per-device info, and preallocates invalid device contexts for all IDs. Paging-domain allocation selects SV57, SV48, or SV39 based on hardware capabilities, initializes generic RISC-V page-table ops, and allocates a PSCID. Attach validates hardware page-table support, links the device to the domain, writes FSC/PSCID context into the device directory, invalidates directory and translation caches, unlinks any old paging domain, and updates per-device state.

IOTLB invalidation iterates RCU-protected domain bonds, de-duplicates by IOMMU, emits address-specific invalidations below the 2 MiB threshold, otherwise invalidates the whole PSCID, then synchronizes with IOFENCE. Blocking attach clears the valid context so transactions fault. Identity attach programs bare first-stage translation with the context valid bit.

## Dependencies
The implementation depends on `iommu-bits.h` architecture encodings, `iommu.h` shared object definitions, generic IOMMU APIs, generic page-table RISC-V 64-bit APIs, `iommu-pages.h`, ACPI RIMT, PCI helpers for grouping, RCU/list/IDA/atomic primitives, and front-end supplied MMIO base, IRQs, capability values, and interrupt mode.

## Integration Points
PCI and platform front-ends allocate and fill `struct riscv_iommu_device`, then call `riscv_iommu_init()`. Firmware device IDs enter through OF xlate or ACPI IOMMU metadata. The generic IOMMU core calls `riscv_iommu_ops`. The generic page-table subsystem supplies map/unmap implementations via `IOMMU_PT_DOMAIN_OPS(riscv_64)` and returns FSC/PPN info used for device contexts.

## Risks
The implementation is highly dependent on architectural ordering. Bonding and device-directory updates rely on explicit memory barriers to avoid races between new attachments and page-table invalidations. Fault handling is currently report-only, with no recovery beyond queue drain. The code assumes first-stage-only operation for now; comments mark second-stage, SVA, PASID, and non-leaf invalidation support as future work. Queue timeout and hardware WARL probing failures can leave init partially complete. Device context updates may cause transient faults if a device is active during reprogramming.

## Test/Build Signals
Build requires the `GENERIC_PT_IOMMU` namespace and RISC-V generic page-table support. Runtime signals include successful DDTP mode programming, command and fault queue allocation/enablement, sysfs and IOMMU core registration, and absence of queue memory-fault/overflow warnings. Functional tests should cover SV39/SV48/SV57 selection, attach to paging/identity/blocking domains, map/unmap invalidation, multi-device and multi-IOMMU bond de-duplication, kdump disable recovery, OF IDs, ACPI RIMT registration, queue IRQ handling, and fault queue decoding.
