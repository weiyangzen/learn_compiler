# Research: sources/linux/sound/mips/snd-n64.c

## Purpose
This file implements the ALSA playback-only platform driver for Nintendo 64 audio. It programs the N64 AI and MI registers, maintains a private coherent ring buffer to satisfy double-buffered hardware timing, exposes one S16_BE stereo PCM stream, and handles AI interrupts.

## Important APIs and Data Structures
The central structure is `struct n64audio`, containing mapped AI/MI register bases, a coherent ring buffer, ALSA card pointer, and one playback channel state with substream, current/next positions, period write size, buffer size, and lock.

Important functions include `n64audio_write_reg()`, `n64mi_write_reg()`, `n64mi_read_reg()`, `n64audio_push()`, `n64audio_isr()`, `hw_rule_period_size()`, PCM callbacks `n64audio_pcm_open()`, `n64audio_pcm_prepare()`, `n64audio_pcm_trigger()`, `n64audio_pcm_pointer()`, `n64audio_pcm_close()`, and init-only `n64audio_probe()`/`n64audio_init()`.

## Control Flow
Initialization uses `platform_driver_probe()` from module init, allocates an ALSA card with `struct n64audio` as private data, allocates a 32 KiB coherent ring buffer, maps MI and AI resources, creates a playback PCM, requests the platform IRQ, and registers the card. There is intentionally no unload/remove path because the target is embedded and the init code is discarded.

PCM open installs hardware constraints: integer periods, even period size step, and a custom rule that avoids power-of-two period sizes to sidestep a DMA erratum. Prepare computes AI DAC and bitclock divisors from the requested rate, resets positions, records period size and buffer size, and stores the substream. Trigger start queues the first period, enables AI playback, and unmasks AI interrupts in MI; stop disables AI and masks interrupts. On each AI interrupt, the handler acknowledges status, advances the visible position to the previously queued next position, reports period elapsed, and queues another period if the stream is still running.

## Dependencies
The driver depends on Linux platform resources, DMA coherent allocation, MMIO accessors, IRQ APIs, ALSA core/PCM/constraints APIs, and N64-specific platform resources exposing MI and AI register windows plus one IRQ. `CONFIG_SND_N64` requires built-in ALSA.

## Integration Points
The MIPS Kconfig/Makefile build this file for `MACH_NINTENDO64`. The platform device name is `n64audio`. ALSA exposes a single playback PCM named `N64 Audio`; there are no mixer controls and no capture stream.

## Risks
The hardware is double-buffered and one period behind ALSA's normal expectations, so `runtime->delay` and the private ring buffer are essential. Period-size constraints are designed around a documented DMA erratum; relaxing them can trigger bad `(start + len) & 0x3fff` addresses. The IRQ is shared, so the handler must correctly reject non-AI interrupts. There is no module unload support. Buffer sizes are capped at 32 KiB to match coherent allocation and embedded RAM pressure.

## Test and Build Signals
Build success requires `CONFIG_SND_N64=y` and platform AI/MI resources. Runtime success is indicated by a registered `N64 Audio` ALSA card, accepted S16_BE stereo playback rates from 8 kHz to 48 kHz, advancing PCM pointer, and AI interrupts producing period elapsed callbacks. Failure signals include resource mapping errors, IRQ request failure, rejected period sizes, no MI AI interrupt bit, or playback underruns due to missed pushes.
