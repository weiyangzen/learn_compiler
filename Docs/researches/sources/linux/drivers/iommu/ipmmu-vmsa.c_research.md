# Research: sources/linux/drivers/iommu/ipmmu-vmsa.c

## Purpose

This file implements the Renesas IPMMU VMSA IOMMU driver. It registers IPMMU instances with the Linux IOMMU core, creates ARM LPAE stage-1 page tables, assigns hardware contexts, enables device micro-TLBs, handles faults, and restores hardware state across system sleep.

## Important APIs/Data Structures

- `struct ipmmu_features` describes SoC-specific capabilities such as number of contexts, micro-TLB count, root/leaf topology, reserved context, register layout quirks, and cache-snoop behavior.
- `struct ipmmu_vmsa_device` tracks a hardware IPMMU instance, its root, register base, context bitmap, per-context domains, micro-TLB-to-context mapping, and optional ARM DMA mapping.
- `struct ipmmu_vmsa_domain` wraps `struct iommu_domain`, `io_pgtable_cfg`, `io_pgtable_ops`, a context id, mutex, and owning IPMMU.
- `ipmmu_ops` supplies `.domain_alloc_paging`, `.probe_device`, `.release_device`, `.of_xlate`, `.probe_finalize`, `.identity_domain`, and default domain operations.
- The mapping APIs are `ipmmu_map()`, `ipmmu_unmap()`, `ipmmu_flush_iotlb_all()`, `ipmmu_iotlb_sync()`, and `ipmmu_iova_to_phys()`.

## Control Flow

Probe allocates `ipmmu_vmsa_device`, maps registers, applies non-secure alias offsets when required, discovers whether the instance is a root or cache-leaf IPMMU, requests the root IRQ, resets root hardware, reserves context zero if needed, and registers non-root or Gen2 devices with the IOMMU core.

Device-tree translation runs through `ipmmu_of_xlate()`, which gates devices through SoC allow/deny policy, records micro-TLB IDs in the fwspec, and stores the target IPMMU in device IOMMU private data. Domain attachment lazily initializes the domain on first use: it allocates a context from the root IPMMU, creates ARM 32-bit LPAE stage-1 page-table ops, writes TTBR/TTBCR/MAIR/IMCTR registers, and then enables each device micro-TLB to point at the domain context.

Map, unmap, and address translation delegate to `io_pgtable_ops`. TLB flushes write context and micro-TLB flush bits and poll until hardware clears them. The IRQ handler walks active contexts, reads fault status and address registers, clears status, reports page and translation faults via `report_iommu_fault()`, and logs unhandled or fatal conditions.

## Dependencies

The driver depends on the platform bus, OF matching, Renesas SoC identification, Linux IOMMU core, `io-pgtable` ARM LPAE support, optional legacy ARM DMA-IOMMU mapping hooks, DMA mask setup, IRQ handling, runtime register I/O, and system sleep PM callbacks.

## Integration Points

It integrates with device tree through compatible strings for R-Car Gen2/Gen3/Gen4 and RZ variants and through `#iommu-cells` micro-TLB IDs. It exposes an `iommu_device` to the generic IOMMU core and uses `dev_iommu_priv_set()`/fwspec IDs to bind masters. On 32-bit ARM without `CONFIG_IOMMU_DMA`, it creates legacy `arm_iommu_create_mapping()` mappings for DMA ops.

## Risks

Root and leaf IPMMU ordering is delicate; leaf probes defer until the root exists. Context allocation is limited by hardware and fails with `-EBUSY` when exhausted. The allowlist/denylist policy intentionally rejects some SoCs and devices, so new device support requires careful platform validation. Fault reporting uses the IPMMU device as a placeholder because the faulting master is not identified from the IOVA, reducing diagnostic precision.

## Test/Build Signals

Build signals include successful compilation with OF, platform, IOMMU, and `io-pgtable` support. Runtime signals include IPMMU registration in sysfs, domain attach messages showing context IDs, successful DMA through allowlisted devices, no TLB sync timeouts, correct fault logs on invalid mappings, and resume paths restoring active contexts and micro-TLBs.
