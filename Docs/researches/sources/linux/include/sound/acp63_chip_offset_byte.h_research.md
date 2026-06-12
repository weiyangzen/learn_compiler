# Research: sources/linux/include/sound/acp63_chip_offset_byte.h

## Purpose
This header is an AMD ACP 6.3 byte-offset register map. It provides symbolic offsets for DMA, AXI address translation, clock/reset, always-on, PDM, SoundWire, I2S, error/status, and scratch-register blocks.

## Important APIs/Data Structures
The file contains only `#define` constants. Major groups include `ACP_DMA_*` channel registers, `ACPAXI2AXI_ATU_*` page/base/ctrl registers, `ACP_SOFT_RESET`, `ACP_CONTROL`, `ACP_STATUS`, power/wake/pad controls, PDM and SoundWire registers, I2S stream controls, error reason registers, SoundWire CORB/RIRB command buffers, and `ACP_SCRATCH_REG_0`. Offsets are byte offsets from the ACP MMIO base.

## Control Flow
There is no executable control flow. ACP drivers use these offsets with MMIO read/write helpers to reset the IP, configure address translation, program DMA descriptors, enable clocks or pads, control audio links, inspect interrupt/error state, and access scratch space.

## Dependencies
The header is self-contained and has no type dependencies. It assumes callers know the ACP MMIO base and use the offsets in the correct access width and block context.

## Integration Points
It integrates with AMD ACP machine, PCI, DMA, PDM, I2S, and SoundWire driver code that needs ACP 6.3 register addresses. The naming groups mirror hardware blocks and become the stable contract between ACP driver logic and the SoC register layout.

## Risks
All values are hardware ABI offsets; a one-nibble error can redirect writes to unrelated registers. Some names represent repeated channel groups, and driver loops must preserve register spacing and valid channel counts. Access ordering matters in reset, DMA descriptor, and SoundWire command-buffer paths even though this header cannot express ordering constraints.

## Test/Build Signals
Build signals are simple include coverage in ACP 6.3 drivers. Runtime signals include successful ACP reset/status polling, DMA position updates, no SoundWire CORB/RIRB timeout, valid I2S/PDM stream start, and error registers remaining clear under audio playback/capture.

