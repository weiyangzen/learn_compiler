# Research: sources/linux/arch/sparc/include/asm/iommu_32.h

## Purpose
Defines the sun4m SPARC32 IOMMU register block, fault/status bits, DVMA PTE encoding, and invalidate helpers.

## Important APIs/Data Structures
- `struct iommu_regs` maps the three-page IOMMU register aperture.
- `struct iommu_struct` holds register pointer, page table, managed DVMA range, and usage bitmap.
- Constant groups cover control-range selection, async fault status, SBUS configuration, memory fault status, module ID, and IOPTE format.
- Inline helpers `iommu_invalidate()` and `iommu_invalidate_page()`.

## Control Flow
Platform setup programs `control` and `base`, then DMA mapping code writes `page_table` entries and invalidates the entire IOMMU or a single page after updates. Fault registers provide postmortem information when DMA translation or parity errors occur.

## Dependencies
- Includes `asm/page.h` and `asm/bitext.h`.
- Uses SBUS write helpers for register invalidation.

## Integration Points
SPARC32 SBUS DMA support and low-level IOMMU fault handling consume this header. It sits between page-table-like software allocation and hardware register programming.

## Risks
Register layout and flush semantics must match hardware exactly. The managed DVMA range and page-table encoding are tightly coupled; wrong masks will create invalid bus addresses or silent DMA corruption.

## Test/Build Signals
Build signal is inclusion by sun4m DMA code. Runtime signals are successful DMA mappings plus meaningful fault reports when hardware errors are injected or observed.
