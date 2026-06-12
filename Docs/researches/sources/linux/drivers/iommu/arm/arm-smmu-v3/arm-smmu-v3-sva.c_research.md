# Research: sources/linux/drivers/iommu/arm/arm-smmu-v3/arm-smmu-v3-sva.c

## Purpose

This file implements Shared Virtual Addressing for ARM SMMUv3. It builds SVA context descriptors from CPU `mm_struct` state, checks SVA hardware compatibility, registers MMU notifiers, attaches PASIDs to devices, invalidates secondary TLBs, and frees SVA domains safely.

## Important APIs/Data Structures

- `arm_smmu_make_sva_cd()` constructs an SVA context descriptor with ASID, TCR, TTBR0, MAIR, stall/read/write attributes, and an aborting release form when `mm` is `NULL`.
- `arm_smmu_sva_supported()` validates SMMU features against CPU address-size, ASID, page-size, coherency, VAX, and BBML2 requirements.
- `arm_smmu_sva_domain_alloc()` creates an `IOMMU_DOMAIN_SVA` domain, allocates an ASID from `arm_smmu_asid_xa`, registers an MMU notifier, and sets page-size/invalidation metadata.
- `arm_smmu_sva_set_dev_pasid()` writes an SVA context descriptor into a device PASID slot through `arm_smmu_set_pasid()`.
- `arm_smmu_mmu_notifier_ops` handles range invalidation, mm release, and deferred notifier free.
- `arm_smmu_sva_notifier_synchronize()` waits for deferred notifier frees.

## Control Flow

Allocation checks that the master SMMU advertises SVA, allocates a normal SMMU domain, marks it SVA, constrains its page-size bitmap to the CPU page size, allocates an ASID, installs notifier ops, and registers the notifier. Device PASID attach takes a reference on the mm to prevent release during attach, builds a live SVA CD using the mm's page table and the domain ASID, calls `arm_smmu_set_pasid()`, and drops the mm reference.

When the CPU mm invalidates a range, the notifier computes the size from `[start, end)` and calls `arm_smmu_domain_inv_range()`. On mm release, it rewrites every attached context descriptor to a valid but aborting SVA CD, then invalidates the domain. Domain free invalidates the domain before ASID reuse, erases the ASID from the global xarray, and releases the notifier, with actual domain memory free deferred to the notifier free callback.

## Dependencies

The file depends on Linux MM, MMU notifier, scheduler-mm, KUnit visibility exports, `arm-smmu-v3.h`, and ARM LPAE io-pgtable encodings. It reads arm64 CPU feature registers and system capability helpers for address-size, ASID, permission overlay, and GCS constraints.

## Integration Points

The local Makefile includes this file under `CONFIG_ARM_SMMU_V3_SVA`, and Kconfig selects `IOMMU_SVA`, `IOMMU_IOPF`, and `MMU_NOTIFIER`. Core SMMUv3 code uses `arm_smmu_sva_supported()` during feature setup and exposes `arm_smmu_sva_domain_alloc()` as SVA domain allocation. KUnit tests call `arm_smmu_make_sva_cd()` through the KUnit export.

## Risks

SVA relies on strict CPU/SMMU compatibility: page size, output address size, ASID width, coherency, and optional architectural features must match. The release path intentionally keeps context descriptors valid but aborting to avoid bad-CD events while DMA may still be active. ASID reuse is protected by a domain invalidation, but notifier callbacks can race and are accepted as harmless extra invalidations. Permission overlay and GCS are explicitly ignored by SVA devices, with a warning.

## Test/Build Signals

Build requires `CONFIG_ARM_SMMU_V3_SVA`; KUnit tests also depend on it. Runtime validation includes SVA feature acceptance/rejection, ASID allocation exhaustion handling, PASID attach success and failure, MMU notifier range invalidations producing SMMU invalidations, mm release rewriting CDs to abort, and domain free waiting through `mmu_notifier_synchronize()` where needed.
