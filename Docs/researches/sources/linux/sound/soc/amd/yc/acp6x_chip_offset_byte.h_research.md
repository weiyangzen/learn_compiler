# Research: sources/linux/sound/soc/amd/yc/acp6x_chip_offset_byte.h

## Purpose
This header is the ACP 6.x Yellow Carp register-offset catalog. It names byte offsets for ACP DMA, expanded AXI-to-AXI ATU groups, clock/reset, always-on, external interrupt, error, scratch, and PDM/WOV-related hardware blocks.

## Important APIs and Data Structures
The file provides preprocessor constants only. Major groups include `ACP_DMA_*`, `ACPAXI2AXI_ATU_PAGE_SIZE_GRP_*`, `ACPAXI2AXI_ATU_BASE_ADDR_GRP_*`, `ACP_SOFT_RESET`, `ACP_CONTROL`, `ACP_CLKMUX_SEL`, `ACP_PGFSM_*`, `ACP_EXTERNAL_INTR_*`, `ACP_SCRATCH_REG_*`, and WOV/PDM offsets consumed by the PDM DMA driver.

## Control Flow
There is no executable flow. Drivers include the file and use its offsets to implement reset/power sequencing, interrupt enable/acknowledge, page-table programming through scratch SRAM, and PDM ring-buffer setup.

## Dependencies
The only direct dependency is the C preprocessor include guard. Its functional dependency is ACP6x hardware documentation; it must match the MMIO layout expected by `acp6x_readl()` and `acp6x_writel()`.

## Integration Points
`acp6x.h` includes this file and becomes the main integration surface for `pci-acp6x.c` and `acp6x-pdm-dma.c`. The offsets are also the common contract between ACP platform initialization and stream-level PDM DMA control.

## Risks
Offsets are absolute ACP addresses, not simple BAR-relative values, so they rely on the private accessor convention. ACP5x and ACP6x register maps are similar but not identical, especially around ATU and interrupt blocks; using the wrong header can lead to writes to unintended registers.

## Test and Build Signals
Build signals are all ACP6x sources compiling with no missing register definitions. Runtime signals are successful ACP power/reset, interrupt delivery through `ACP_EXTERNAL_INTR_STAT`, valid ATU page translation, and DMIC capture without DMA faults.
