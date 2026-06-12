# Research: sources/linux/drivers/iommu/msm_iommu.c

## Purpose

This file implements the legacy Qualcomm MSM/APQ8064 IOMMU driver. It registers MSM SMMU hardware with the IOMMU core, allocates ARMv7S page tables, programs context banks and machine IDs, performs TLB invalidation, and logs context fault state.

## Important APIs/Data Structures

- `struct msm_priv` stores the generic domain, `io_pgtable_cfg`, page-table ops, page-table lock, attached IOMMU list, and owning device.
- `struct msm_iommu_dev` and `struct msm_iommu_ctx_dev` come from `msm_iommu.h` and represent hardware instances and context-bank master records.
- `msm_iommu_ops` provides `.domain_alloc_paging`, `.probe_device`, `.device_group`, `.of_xlate`, `.identity_domain`, and default domain operations.
- TLB operations are supplied by `msm_iommu_flush_ops`, with full, range, walk, and page invalidation helpers.
- Hardware programming uses register macros from `msm_iommu_hw-8xxx.h`.

## Control Flow

Probe allocates an IOMMU device, obtains prepared clocks, maps MMIO, reads `qcom,ncb`, resets global and context registers, performs a PAR sanity check, installs a shared threaded fault IRQ, adds the device to the global list, and registers the `iommu_device`.

OF translation finds the referenced IOMMU instance and records each stream ID/MID in a per-device `msm_iommu_ctx_dev`. Domain attachment initializes ARMv7S page-table ops, finds matching IOMMU hardware by the device node, allocates unused context banks, configures MID-to-context routing, writes context TTBR/TCR/PRRR/NMRR values, enables fault handling and hardware table walks, invalidates the context TLB, and links the hardware into the domain's attached list.

Mapping and unmapping are serialized by the domain page-table lock and delegate to `io_pgtable_ops`. TLB invalidation iterates attached IOMMUs and their context banks while clocks are enabled. Identity attach frees page-table ops, clears allocated contexts, and resets context registers. The fault handler scans all context banks with nonzero FSR, prints key context registers, clears fault bits, and returns.

## Dependencies

The driver depends on platform devices, OF fwspec parsing, Linux IOMMU core, ARMv7S `io-pgtable`, clock APIs, IRQ APIs, global spinlock protection, and the MSM 8xxx register macro header. It also uses generic device grouping.

## Integration Points

Device tree uses compatible `qcom,apq8064-iommu`, `qcom,ncb`, and IOMMU phandle arguments carrying MIDs. The IOMMU core calls its fwspec translation, probe-device, attach, map, unmap, sync-map, and address-translation callbacks. The driver integrates with hardware through context-bank MMIO programming and with fault reporting through a shared IRQ.

## Risks

Global locking is broad and mixes device list, attach, and fault paths. `msm_iommu_attach_dev()` calls domain configuration on each attach and does not visibly guard against repeated page-table allocation for the same domain before scanning hardware. Fault handling is diagnostic only and returns zero rather than `IRQ_HANDLED`. Context ownership is inferred from `master->num`, where context bank zero is a valid hardware index, so state transitions need careful review.

## Test/Build Signals

Build coverage requires the MSM IOMMU driver, ARMv7S io-pgtable support, and the 8xxx register header. Runtime signals include successful probe with context-bank count, valid PAR sanity check, successful IOMMU sysfs registration, DMA mapping through APQ8064 masters, TLB invalidation without clock errors, and useful fault register dumps on invalid accesses.
