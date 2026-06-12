# Research: sources/linux/drivers/iommu/amd/ppr.c

## Purpose

This file handles AMD Peripheral Page Request logging and I/O page-fault integration. It allocates and enables the PPR log, drains hardware PPR entries, converts valid requests into Linux `iopf_fault` events, completes failed requests, and manages per-IOMMU IOPF queues and device membership.

## Important APIs/Data Structures

- `amd_iommu_alloc_ppr_log()`, `amd_iommu_enable_ppr_log()`, `amd_iommu_free_ppr_log()`, and `amd_iommu_restart_ppr_log()` manage the hardware PPR log buffer and MMIO controls.
- `amd_iommu_poll_ppr_log()` drains entries from the hardware ring using head/tail registers.
- `iommu_call_iopf_notifier()` translates a raw PPR entry into an `iopf_fault` and reports it with `iommu_report_device_fault()`.
- `amd_iommu_iopf_init()` and `amd_iommu_iopf_uninit()` create/free a per-IOMMU IOPF queue.
- `amd_iommu_iopf_add_device()` and `amd_iommu_iopf_remove_device()` register devices with the IOPF queue and track `dev_data->ppr`.
- `amd_iommu_page_response()` converts generic IOMMU page responses into AMD PPR completion commands via `amd_iommu_complete_ppr()`.

## Control Flow

Initialization allocates a PPR log, enables the PPR feature bits, writes the log base/length to MMIO, clears head/tail, and enables PPR interrupts/logging. Polling reads head and tail, waits briefly for hardware to finish writing each entry, copies the two raw qwords, optionally clears the entry for non-SNP systems, advances the hardware head pointer, and dispatches the entry. Dispatch rejects unknown request types, missing PCI devices, GN-cleared requests, reserved-format requests, and invalid PASIDs; rejected requests are completed as failures, while valid requests are reported through the generic IOPF notifier path.

IOPF queue setup allocates a named queue per IOMMU. Adding a device requires PRI to be enabled and an existing queue; success marks the device as PPR-capable for later removal and DTE programming. Removing the device drops it from the queue and clears the flag.

## Dependencies

The file depends on AMD IOMMU public/private headers, MMU notifier and delay helpers, `asm/iommu.h`, IOMMU page allocation helpers, PCI lookup, and generic IOPF queue/reporting APIs. It also uses SNP state to decide whether the PPR log entry memory can be cleared.

## Integration Points

The main attach path in `iommu.c` calls `amd_iommu_iopf_add_device()` after enabling PCI PRI and removes the device from IOPF on detach. `amd_iommu_ops.page_response` routes generic page responses to `amd_iommu_page_response()`. IRQ handlers in `iommu.c` call PPR polling, and DTE construction in `iommu.c` reflects `dev_data->ppr` into DTE PPR bits.

## Risks

PPR log polling handles a documented race where the interrupt can arrive before the entry is fully written; reducing the wait could produce invalid events. Invalid PASID handling must complete the request with failure so the device does not wait indefinitely. SNP systems cannot have the log entry cleared, while non-SNP systems use clearing for erratum detection. Device add/remove must match PRI state and queue lifetime or page requests may be reported for unregistered devices.

## Test/Build Signals

Build coverage requires AMD IOMMU PPR/IOPF code and the generic IOPF APIs. Runtime signals include PPR log enablement, overflow restart, PPR interrupt polling, valid page requests arriving as IOPF events, invalid PASIDs producing failure completions, and detach flushing/removing devices from the IOPF queue without later callbacks.
