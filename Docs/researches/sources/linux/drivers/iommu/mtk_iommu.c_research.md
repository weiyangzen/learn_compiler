# Research: sources/linux/drivers/iommu/mtk_iommu.c

## Purpose

This file implements the modern MediaTek M4U/IOMMU driver for multiple SoC generations and IOMMU types. It supports multimedia, infrastructure, and APU IOMMUs, multi-bank hardware, shared page tables, multi-region IOVA layouts, 4GB/34-bit modes, runtime PM, fault handling, and OF/platform integration.

## Important APIs/Data Structures

- `struct mtk_iommu_plat_data` is the central SoC description: platform ID, flags, IOVA regions, larb remaps, bank counts, enabled banks, register variants, reserved regions, component strings, and shared hardware lists.
- `struct mtk_iommu_data` represents one IOMMU device with banks, larb state, clocks, regmaps, protection page, shared-domain pointer, group array, and embedded `iommu_device`.
- `struct mtk_iommu_bank_data` stores per-bank MMIO base, IRQ, TLB lock, parent data, and attached domain.
- `struct mtk_iommu_domain` wraps generic domain state, `io_pgtable_cfg`, page-table ops, selected bank, and a mutex.
- `mtk_iommu_ops` exposes the driver to the IOMMU core, including domain allocation, probe/release, grouping, OF translation, reserved regions, identity domain, and default domain operations.

## Control Flow

Probe allocates device state, creates a protect page, detects 4GB mode when applicable, maps the banked MMIO resource, initializes bank records and IRQ numbers, obtains optional clocks, sets DMA masks for 35-bit page-table addresses, enables runtime PM, parses multimedia larb topology or infrastructure pericfg regmaps, links the device into a shared or private hardware list, registers the IOMMU device, and adds component-master binding for multimedia IOMMUs.

OF translation stores the M4U platform data in device IOMMU private data and appends one fwspec ID per IOMMU phandle. Probe-device validates multimedia larb usage, creates PM device links to larbs, and returns the IOMMU device. Device grouping chooses a group by bank or IOVA region, reusing group objects per first hardware instance.

Attach selects the IOVA region and bank, lazily finalizes the domain on the first hardware in a shared list, allocates ARMv7S io-pgtable ops with MediaTek quirks, initializes the bank hardware and TTBR on first bank use, adjusts the DMA mask for higher regions, and enables the relevant SMI or infrastructure master ports. Map/unmap/iova-to-phys delegate to io-pgtable with 4GB remapping fixups; sync paths flush affected ranges across all hardware sharing the page table.

The fault IRQ decodes fault source, IOVA, PA, write/read state, larb, port, and sub-common fields according to platform flags, reports to the IOMMU core, logs unhandled faults, clears interrupts, and flushes TLBs. Runtime suspend saves global and bank registers and disables clocks; resume restores registers, TTBRs, and performs a full TLB flush.

## Dependencies

The driver depends on OF/platform devices, component framework, SMI larb integration, IOMMU core, ARMv7S io-pgtable quirks, regmap/syscon, runtime PM, clocks, SMCCC for secure firmware configuration on some infra IOMMUs, MediaTek SoC headers, and DT binding port IDs.

## Integration Points

Integration is primarily through device-tree compatible data tables for many MediaTek SoCs, `mediatek,larbs` phandles, pericfg syscon compatibles, and M4U port IDs. It registers an `iommu_device` and `iommu_ops`, manages device links to larbs for PM ordering, and configures SMI larb or infrastructure routing so masters actually issue translated transactions.

## Risks

Platform flags control many register interpretations, so a wrong compatible data entry can break address width, interrupt decoding, banks, or routing. Shared page tables require all hardware in a list to agree on page-table configuration and TLB maintenance. Runtime PM intentionally skips flushes for inactive devices in some paths, relying on resume full flushes. Multi-larb and multi-region validation must reject inconsistent fwspecs to avoid devices sharing the wrong aperture.

## Test/Build Signals

Build coverage requires MediaTek IOMMU, SMI, OF, regmap, component, and io-pgtable support. Runtime signals include successful IOMMU sysfs registration for each compatible, component binding to larbs, correct group assignment by bank/region, DMA through multimedia and infra masters, no TLB flush timeouts, readable fault reports with correct larb/port IDs, and suspend/resume preserving mappings.
