# Research: sources/linux/sound/ppc/snd_ps3_reg.h

## Purpose
This header defines PS3 audio MMIO register offsets and bit masks for interrupts, DMA channels, mute control, serial audio output, SPDIF output, buffer pointers, FIFO data registers, and DMA kick/source/destination/size fields.

## Important APIs/Data Structures
- Register offset macros cover `PS3_AUDIO_INTR_0`, `PS3_AUDIO_INTR_EN_0`, `PS3_AUDIO_CONFIG`, per-channel DMAC registers, audio-port mute/status registers, serial output control, and SPDIF control/status.
- Interrupt macros encode per-DMA-channel status and enable bits.
- AX/AO macros describe mute bits, buffer pointer fields, interrupt condition/enable/status bits, serial output enable/run/reset/data-format fields, and SPDIF data-format fields.
- DMA macros encode kick request/event/status, source/destination targets, audio FIFO destinations, and DMA size/count masks.

## Control Flow
The header has no executable flow. `snd_ps3.c` uses the macros to read, write, set, and mask hardware registers through `read_reg()`, `write_reg()`, `update_reg()`, and `update_mask_reg()`.

## Dependencies
It is self-contained but semantically depends on PS3 audio hardware register layout. `snd_ps3.h` refers to `PS3_AUDIO_DMASIZE_BLOCKS_MASK` through `PS3_AUDIO_DMAC_MAX_BLOCKS`, so include ordering matters in the C file.

## Integration Points
`snd_ps3.c` uses these definitions in DMA stop verification, DMA programming, interrupt handling, mute/fixup setup, AV setting changes, MMIO initialization, and startup silence priming.

## Risks
Register bit mistakes can cause stuck DMA, missed interrupts, muted outputs, invalid audio data formatting, or writes to the wrong FIFO channel. Some macros encode big hardware diagrams and fixed channel numbering, so future multi-output support must audit channel arithmetic carefully.

## Test/Build Signals
Build validation is successful PS3 driver compilation with all referenced register masks defined. Runtime signals include correct interrupt acknowledgement, DMA kick status transitions, serial output buffer-empty interrupts, valid SPDIF/serial data format selection, and no need to force `PS3_AUDIO_CONFIG_CLEAR` during normal stop.
