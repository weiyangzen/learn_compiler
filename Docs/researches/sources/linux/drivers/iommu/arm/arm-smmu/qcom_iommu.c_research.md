# Research: sources/linux/drivers/iommu/arm/arm-smmu/qcom_iommu.c

## Purpose

This file implements the older Qualcomm secure IOMMU driver for `qcom,msm-iommu-v1` and `qcom,msm-iommu-v2` devices. It is separate from the generic ARM SMMU platform driver but reuses ARM SMMU context-bank register definitions to program Qualcomm context banks, secure firmware state, io-pgtables, TLB invalidation, and Linux IOMMU domain operations.

## Important APIs/Data Structures

- `struct qcom_iommu_dev` represents a parent IOMMU device, including clocks, optional local base, secure ID, max ASID, child context array, and `iommu_device`.
- `struct qcom_iommu_ctx` represents one context bank with MMIO base, ASID, secure/secured flags, and current domain.
- `struct qcom_iommu_domain` wraps an io-pgtable domain, lock, initialization mutex, owning IOMMU, and fwspec.
- `qcom_iommu_ops` is the Linux `iommu_ops` implementation, with identity domain and default paging ops.
- `qcom_iommu_sec_ptbl_init()` allocates and initializes the secure page table through Qualcomm SCM calls when secure context banks exist.

## Control Flow

The init function registers the child context-bank driver first, then the parent IOMMU driver. Parent probe determines the largest ASID from child nodes, allocates a flexible `ctxs[]` array, maps optional local registers, obtains iface/bus/TBU clocks, reads `qcom,iommu-secure-id`, initializes secure page-table memory if needed, enables runtime PM, populates child context devices, registers with the IOMMU core, and optionally configures interrupt selection as non-secure.

Each child context probe maps the context-bank registers, requests its fault IRQ, determines ASID from `qcom,ctx-asid` or `reg`, notes secured context-bank type, clears stale faults for programmable contexts, and stores itself in the parent `ctxs[]` array. Device-tree xlate stores the parent IOMMU in `dev_iommu_priv`, validates ASID references, and adds fwspec IDs. Domain attach powers the IOMMU, initializes a 32-bit ARM LPAE stage-1 io-pgtable if not already initialized, restores secure config per ASID, and programs each non-secured context bank with TTBR/TCR/MAIR/SCTLR. Map/unmap/iova lookup wrap io-pgtable ops under `pgtbl_lock`; unmap and flush paths also resume the IOMMU to avoid unclocked TLB invalidation.

## Dependencies

The driver depends on Linux IOMMU core, io-pgtable, device tree and platform-device helpers, runtime PM, clocks, Qualcomm SCM firmware, DMA mapping for secure page-table allocation, and ARM SMMU register/TCR definitions from `arm-smmu.h`.

## Integration Points

- Device-tree bindings provide parent IOMMU nodes and child context-bank nodes; client `iommus` properties reference ASIDs.
- The IOMMU core calls `qcom_iommu_ops` for xlate, probe, attach, map, unmap, TLB sync, and identity attach.
- Qualcomm SCM calls restore secure configuration and initialize secure page-table memory.
- Runtime PM and device links keep the parent IOMMU powered while clients are active.

## Risks

The domain supports only one parent IOMMU and assumes fwspec IDs directly index valid context banks. Secured contexts cannot be programmed by Linux, so the code only records the domain and depends on firmware state. `qcom_iommu_flush_iotlb_all()` computes a containing `struct io_pgtable` from `pgtbl_ops` before the null check, so callers must avoid invoking it before page-table ops are published. Unmap paths use `pm_runtime_get_sync()` because clients may be powered off when DMA buffers are released; failure to handle PM errors could still lead to register accesses on unavailable hardware. Secure page-table allocation is process-global via a static `allocated` flag, so multi-device behavior assumes one-time global secure setup.

## Test/Build Signals

Build signals include `qcom_scm` availability, OF platform population, and ARM SMMU register definitions. Runtime validation should show parent probe, child context probes for expected ASIDs, secure page-table initialization when secure contexts are present, successful `iommu_device_register()`, and no fault IRQ storms. Functional testing should cover client attach, map/unmap, identity detach, runtime suspend/resume, secured and non-secured context-bank handling, and injected context faults.
