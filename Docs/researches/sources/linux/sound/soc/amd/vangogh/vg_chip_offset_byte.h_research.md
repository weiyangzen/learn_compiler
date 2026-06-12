# Research: sources/linux/sound/soc/amd/vangogh/vg_chip_offset_byte.h

## Purpose
This header is the ACP 5.x register-offset catalog for the AMD Vangogh ASoC drivers. It gives symbolic byte offsets for ACP DMA, AXI-to-AXI ATU, clock/reset, interrupt, power, scratch SRAM, I2S, and PDM/WOV registers so driver code can program hardware without embedding raw addresses.

## Important APIs and Data Structures
The file exports only preprocessor constants. Important groups include `ACP_DMA_*` channel registers, `ACPAXI2AXI_ATU_*` page translation registers, `ACP_SOFT_RESET`, `ACP_CONTROL`, `ACP_STATUS`, `ACP_EXTERNAL_INTR_*`, `ACP_PGFSM_*`, `ACP_SCRATCH_REG_*`, and WOV/PDM/I2S offsets. There are no functions or C structures.

## Control Flow
The header has no executable control flow. Runtime flow is indirect: ACP platform and DMA drivers include it through their private headers and combine these offsets with an ioremapped ACP base to poll power/reset state, program DMA descriptors or ATU entries, configure clocks, and acknowledge interrupts.

## Dependencies
It depends only on the C preprocessor and include guards. Semantic dependencies are the ACP 5.x hardware register map and the drivers that interpret these offsets.

## Integration Points
Integration is through Vangogh ACP source files such as PCI, PCM/DMA, I2S, and machine support. The constants are the low-level ABI between the Linux driver and the ACP MMIO block.

## Risks
Any wrong offset can cause silent hardware misconfiguration, interrupt loss, or writes to unrelated MMIO registers. Because offsets are absolute ACP physical offsets, users must pair them with the matching accessor convention; mixing ACP 5.x offsets with ACP 6.x logic would be high risk.

## Test and Build Signals
Build signals are successful compilation of all Vangogh ACP drivers that include this header and no duplicate or missing macro errors. Runtime signals are successful ACP reset/power-up, DMA progress, interrupt acknowledgement, and working playback/capture paths on Vangogh hardware.
