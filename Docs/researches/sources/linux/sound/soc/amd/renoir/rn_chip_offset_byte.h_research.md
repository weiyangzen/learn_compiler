# Research: sources/linux/sound/soc/amd/renoir/rn_chip_offset_byte.h

## Purpose

`rn_chip_offset_byte.h` is the Renoir ACP3.1 register offset catalog. It provides symbolic ACP register offsets for DMA, AXI2AXI ATU, clock/reset, interrupt/status, PGFSM, scratch, and WOV/PDM blocks used by the Renoir PCI and PDM DMA drivers.

## Important APIs/Data Structures

- The header guard is `_rn_OFFSET_HEADER`.
- Register groups include `ACP_DMA_*`, `ACPAXI2AXI_ATU_*`, `ACP_SOFT_RESET`, `ACP_CONTROL`, `ACP_EXTERNAL_INTR_*`, `ACP_PGFSM_*`, `ACP_CLKMUX_SEL`, scratch registers, and PDM/WOV registers such as ring buffer, clock, enable, DMA enable, watermark, and linear position counters.
- The file is macro-only and exports register names consumed through `rn_acp3x.h`.

## Control Flow

There is no executable control flow. Drivers add these absolute offsets to the mapped ACP base and use `rn_readl()` / `rn_writel()` from `rn_acp3x.h` to normalize the address for MMIO access.

## Dependencies

The header has no runtime dependencies. It is included by `rn_acp3x.h`, which is then included by the Renoir PCI, PDM DMA, and machine files.

## Integration Points

`rn-pci-acp3x.c` uses these offsets for ACP power, reset, interrupts, and clock muxing. `acp3x-pdm-dma.c` uses them for PTE programming, WOV/PDM setup, interrupt enablement, and pointer counters.

## Risks

Wrong numeric offsets would produce runtime hardware failures that the compiler cannot detect. The absolute-offset convention must remain paired with the `rn_readl()`/`rn_writel()` subtraction helper. Since many related registers are adjacent, copy/paste mistakes in this table can route DMA programming to an unintended register.

## Test/Build Signals

Build signals are no undefined ACP register macros in Renoir sources. Runtime signals include ACP reset and clock mux writes taking effect, PDM interrupts clearing through `ACP_EXTERNAL_INTR_STAT`, and WOV linear position counters advancing from the offsets named here.
