# Research: sources/linux/sound/pci/cs5535audio/cs5535audio.h

## Purpose

`cs5535audio.h` defines the CS5535/CS5536 audio controller register interface, DMA descriptor structures, per-device state, DMA operation table, and optional OLPC helper declarations used by the CS5535audio driver files.

## Important APIs and Data Structures

- `cs_writel()`, `cs_writeb()`, `cs_readl()`, `cs_readw()`, and `cs_readb()` wrap port I/O at `cs5535audio->port + reg`.
- Register offsets cover codec/GPIO status, codec control, interrupt status, playback BM0, capture BM1, PRD pointers, status, and DMA pointers.
- Bit definitions include IRQ source positions, BM status/control flags, AC97 command/status flags, AC link shutdown/reset flags, and PRD control flags.
- `struct cs5535audio_dma_desc` is the little-endian PRD entry with address, size, and control bits.
- `struct cs5535audio_dma_ops` abstracts playback versus capture BM register operations.
- `struct cs5535audio_dma` stores descriptor DMA memory, active substream, buffer geometry, saved PRD, and open state.
- `struct cs5535audio` stores ALSA card, AC97, PCM, IRQ, PCI device, I/O port, register lock, substream pointers, and both DMA engines.

## Control Flow

The header does not execute control flow, but its type layout drives the runtime flow: core probe initializes `struct cs5535audio`, PCM setup assigns DMA ops and descriptor buffers, interrupts reference the substream pointers, and PM iterates over the `dmas` array to save/restore PRD state. OLPC functions either resolve to real declarations under `CONFIG_OLPC` or inline no-op stubs otherwise.

## Dependencies

The header depends on ALSA card/AC97/PCM/DMA types included by users before or alongside it, Linux endian types, PCI device state, and port I/O helpers. The `snd_cs5535audio_pm` declaration is consumed only when PM support is built into the core driver.

## Integration Points

All CS5535audio implementation files include this header. It is the ABI between `cs5535audio.c`, `cs5535audio_pcm.c`, `cs5535audio_pm.c`, and `cs5535audio_olpc.c`. It also hides OLPC conditionals from the PCM and mixer paths by providing no-op inline helpers for non-OLPC builds.

## Risks

The PRD and DMA address fields are 32-bit, matching the driver's 32-bit DMA mask requirement. Any future relaxation of DMA masks would require descriptor format review. Register macros assume port I/O BAR semantics. `playback_substream` and `capture_substream` are global per device, so interrupt safety depends on ALSA open/close and DMA stop ordering.

## Test and Build Signals

Build signals are clean compilation across `CONFIG_OLPC` and non-OLPC variants and across `CONFIG_PM_SLEEP` variants. Runtime signals are correct BM0/BM1 register access, valid PRD descriptor interpretation by hardware, and capture open/close behavior that compiles to OLPC control changes only when configured.
