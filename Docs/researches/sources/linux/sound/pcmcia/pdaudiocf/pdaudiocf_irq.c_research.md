# Research: sources/linux/sound/pcmcia/pdaudiocf/pdaudiocf_irq.c

## Purpose
This file handles PDAudioCF interrupts and moves captured audio from the card SRAM/FIFO into the ALSA PCM ring buffer. It contains the top-half IRQ classifier, the threaded transfer worker, and format-specific sample unpacking helpers.

## Important APIs/Data Structures
- `pdacf_interrupt()` is the primary IRQ handler and returns `IRQ_WAKE_THREAD` when PCM data should be drained.
- `pdacf_threaded_irq()` reads hardware read/write pointers, computes available frames, transfers samples, advances period accounting, and calls `snd_pcm_period_elapsed()`.
- `pdacf_transfer()` dispatches to helpers for mono/stereo, 16/24/32-bit containers, little/big-endian byte order, and byte-swapping.
- Transfer state is read from `struct snd_pdacf` fields such as `pcm_substream`, `pcm_area`, `pcm_hwptr`, `pcm_tdone`, `pcm_size`, `pcm_period`, `pcm_channels`, `pcm_frame`, `pcm_sample`, `pcm_little`, `pcm_swab`, and `pcm_xor`.

## Control Flow
The hard IRQ first rejects stale, unconfigured, or suspended chips. It reads `PDAUDIOCF_REG_ISR`, logs SRAM overrun, and wakes the thread only if level/overrun status is relevant and a PCM substream exists. It also invokes `snd_ak4117_check_rate_and_errors()` when IRQ register context is available. The threaded handler validates that a running PCM stream exists, derives byte distance between `RDP` and `WDP`, converts it to frames, applies a safety reduction for large chunks, then copies data through `pdacf_transfer()`. After copying, it advances `pcm_hwptr` in period-sized steps under `reg_lock` and emits ALSA period notifications outside the locked section.

## Dependencies
The file depends on PDAudioCF register macros, raw `inw()` I/O, ALSA PCM runtime APIs, AK4117 rate/error checking, and Linux threaded IRQ semantics. The sample unpacking logic depends on the format decisions made by `pdaudiocf_pcm.c`.

## Integration Points
`pdacf_interrupt()` and `pdacf_threaded_irq()` are registered by the PCMCIA/resource layer outside this file. `pdaudiocf_pcm.c` prepares the `pcm_*` fields consumed here and starts/stops the hardware record bit. The AK4117 object initialized in `pdaudiocf_core.c` is used to track external signal quality while interrupts are flowing.

## Risks
Pointer arithmetic is tightly coupled to the FPGA sample packing format; mistakes in `pcm_frame`, `pcm_sample`, endian flags, or unsigned XOR handling corrupt captured audio. The hard IRQ returns `IRQ_HANDLED` for stale/unconfigured chips, which may mask shared IRQ diagnostics. Period notification interleaves lock/unlock cycles, so close/stop paths must keep `pcm_substream` lifetime stable.

## Test/Build Signals
Build success requires the PDAudioCF driver and ALSA PCM APIs. Runtime checks should cover capture in every advertised format and channel count, period elapsed cadence, no SRAM overrun logs, correct behavior after underrate/overrate external signal changes, and no buffer pointer wrap glitches during long captures.
