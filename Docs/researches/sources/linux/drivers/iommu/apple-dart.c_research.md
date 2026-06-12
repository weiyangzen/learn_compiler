# Research: sources/linux/drivers/iommu/apple-dart.c

## Purpose

This file is the IOMMU API driver for Apple's DART hardware. It discovers DART instances from device tree, manages stream IDs, programs TTBR/TCR registers for translation, bypass, or blocked DMA, allocates Apple DART io-pgtable instances, handles DART faults, and exposes an `iommu_ops` implementation for devices using Apple stream mappings.

## Important APIs/Data Structures

- `struct apple_dart_hw` captures per-SoC register layout and behavior, including hardware type, fault IRQ handler, TLB invalidation function, page-table format, stream count, lock/error/TCR/TTBR registers, and TTBR encoding.
- `struct apple_dart` is per-controller state: device, MMIO, IRQ, clocks, stream count, page size, input/output address sizes, bypass capability, IOMMU core object, group lookup table, and suspend state.
- `struct apple_dart_stream_map` and `struct apple_dart_atomic_stream_map` represent DART plus stream-ID bitmaps for devices and domains.
- `struct apple_dart_domain` owns io-pgtable ops, finalization state, init mutex, stream maps, and the core IOMMU domain.
- `struct apple_dart_master_cfg` is stored in device private data by `apple_dart_of_xlate()` and records all DART streams for a device.
- `apple_dart_iommu_ops` supplies identity, blocked, paging allocation, probe/release, grouping, DT xlate, default-domain policy, reserved regions, and paging domain ops.

## Control Flow

Probe allocates `struct apple_dart`, maps registers, obtains IRQ and clocks, reads hardware parameters, derives page size, stream count, address widths, and bypass support, resets the hardware, registers the IRQ handler, and registers the IOMMU device. Device-tree translation creates or extends a master config for each device, validates that multiple DARTs for one device share compatible page-size and input-address parameters, intersects bypass support, and records stream IDs.

Paging domain attach finalizes the domain on first use by allocating an Apple DART io-pgtable using the first controller's geometry, recording domain stream maps, and setting aperture metadata. It then adds the device's streams to the domain and programs each stream map with TTBRs, translation TCR, and TLB invalidation. Identity attach enables bypass if all involved DARTs support it; blocked attach disables DMA. Fault IRQ handlers decode t8020/t6000 or t8110 error registers, log the fault, and acknowledge/clear hardware state.

Suspend saves TCR and TTBR registers per stream, while resume resets the DART and restores the saved registers.

## Dependencies

The file depends on Linux platform, OF, PCI, clocks, interrupts, bitfield, io-pgtable, IOMMU, DMA-IOMMU reserved-region helpers, and Apple DART-specific io-pgtable formats. It conditionally uses Apple PCIe MSI doorbell configuration for reserved MSI regions.

## Integration Points

Device tree binds devices to DART streams through `.of_xlate`. The IOMMU core consumes `apple_dart_iommu_ops`, default domain ops, identity and blocked domains, and group callbacks. The io-pgtable subsystem supplies Apple DART page-table operations. PCI grouping is integrated for PCI devices, and `iommu_dma_get_resv_regions()` contributes generic DMA reserved regions after the driver adds the Apple PCIe MSI doorbell region when applicable.

## Risks

Domain finalization uses the first stream map's DART geometry and requires later streams to be compatible; missed incompatibility would program wrong address geometry. Stream maps in domains use atomic bitmaps to tolerate concurrent attach/detach-like updates, but DART pointers are immutable assumptions. Hardware reset refuses locked DARTs and disables all DMA before enabling streams globally. Bypass defaults are constrained by hardware support and page-size mismatch, and forced identity for unsupported page sizes can reduce isolation. Fault handling is diagnostic only and does not recover mappings.

## Test/Build Signals

Build signals include successful module build with OF/platform/IOMMU and Apple DART io-pgtable formats. Runtime validation should show DART initialization logs with page size, stream count, bypass, and address sizes; DT stream translation should populate device groups; DMA domains should map/unmap through io-pgtable and trigger TLB invalidation; identity and blocked domains should change TCR state; fault injection should produce decoded translation-fault logs; suspend/resume should preserve stream TTBR/TCR programming.
