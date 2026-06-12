# Research: sources/linux/arch/mips/alchemy/common/setup.c

## Purpose
This file provides Alchemy-wide early platform memory setup. It decides whether DMA should be globally treated as coherent, applies a CPU erratum workaround for the Config[OD] bit, invokes board-specific setup, and initializes the generic MIPS I/O and memory resource ranges.

## Important APIs/Data Structures
- `plat_mem_setup()` is the machine hook that runs during early boot.
- `alchemy_dma_coherent()` derives the DMA coherency policy from `alchemy_get_cputype()` and the CP0 PRID revision.
- `fixup_bigphys_addr()` and `io_remap_pfn_range_pfn()` are optional helpers behind `CONFIG_MIPS_FIXUP_BIGPHYS_ADDR` for translating PCI memory window addresses.
- Global kernel state touched here includes `dma_default_coherent`, `ioport_resource`, and `iomem_resource`.

## Control Flow
`plat_mem_setup()` first calls `alchemy_set_lpj()` to establish delay calibration, then toggles Config[OD] depending on `au1xxx_cpu_needs_config_od()`. After that it sets `dma_default_coherent`, calls `board_setup()` for board-level identification and pin/device preparation, and finally exposes the architecture I/O and MMIO address ranges to the generic resource tree. If big physical address fixup is enabled, PCI-window PFNs are remapped through `fixup_bigphys_addr()` before user mappings are created.

## Dependencies
- Linux init/resource/DMA headers for boot hooks and resource objects.
- MIPS CP0 helpers from `<asm/mipsregs.h>`.
- Alchemy SoC helpers and constants from `<au1000.h>`.
- A board-specific `board_setup()` implementation supplied by the selected board support code.

## Integration Points
This file is the bridge between generic MIPS boot and Alchemy board support. Downstream code in device setup, PCI mapping, and DMA APIs depends on the coherency decision made here. The optional PFN remap helper is exported for code paths that map PCI memory windows into userspace.

## Risks
- The Au1200 revision check hard-codes a special-case USB coherency limitation; an incorrect revision decode would misconfigure DMA semantics.
- Clearing or setting Config[OD] globally trades correctness against bus performance and is sensitive to CPU errata.
- The PCI fixup helper assumes the standard Alchemy PCI window layout; nonstandard boards would need different ranges.

## Test/Build Signals
- Builds are sensitive to `CONFIG_MIPS_FIXUP_BIGPHYS_ADDR`.
- Boot-time success signals include reaching board setup without panic and correct `/proc/iomem` and DMA behavior.
- PCI MMIO mappings on Au1500-class systems are an indirect runtime check for the big-phys fixup path.
