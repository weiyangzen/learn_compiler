# Research: sources/linux/sound/pci/atiixp.c

## Purpose

`atiixp.c` is the ALSA PCI driver for ATI IXP AC97 audio controllers. It handles PCI setup, AC-link reset and codec probing, AC97 mixer creation, analog and S/PDIF PCM device setup, DMA descriptor rings, interrupts, proc register dumps, and suspend/resume.

## Important APIs and Data Structures

Core state is `struct atiixp`, which holds the ALSA card, PCI/MMIO state, AC97 bus/codecs, DMA streams, PCM devices, locks, channel limits, and S/PDIF mode. DMA data is represented by `struct atiixp_dma_desc`, `struct atiixp_dma_ops`, and `struct atiixp_dma`. Important callbacks include `snd_atiixp_pcm_*`, `snd_atiixp_*_prepare()`, `snd_atiixp_interrupt()`, `snd_atiixp_mixer_new()`, `snd_atiixp_init()`, and `snd_atiixp_probe()`.

## Control Flow

Probe allocates a managed ALSA card, maps BAR0, requests IRQ, resets the AC-link, detects codecs, creates AC97 mixers, creates analog and optional S/PDIF PCMs, starts the chip, registers the card, and stores drvdata. PCM open enables the selected DMA engine, hw_params builds a ring of linked descriptors, prepare programs AC97 slots and interleave/reorder bits, trigger starts/stops transfer bits under `reg_lock`, interrupts report XRUNs or elapsed periods, and hw_free tears down descriptors and AC97 PCM bindings.

## Dependencies

The driver depends on Linux PCI/MMIO/IRQ/PM APIs, ALSA core, PCM, AC97, info/proc, DMA mapping, mutexes, and module parameters. It supports ATI SB200/SB300/SB400/SB600 PCI IDs.

## Integration Points

It integrates with ALSA card registration, AC97 bus/mixer infrastructure, PCM ops, channel-map controls, managed DMA buffers, PCI PM callbacks, and `/proc/asound` register diagnostics.

## Risks

DMA descriptors use 32-bit addresses, so DMA mask setup and buffer placement matter. S/PDIF can share analog playback DMA when `spdif_aclink` is enabled, requiring `open_mutex` serialization. Codec detection relies on interrupt status side effects. Register programming is hardware-specific and must stay under the right spinlock. Multichannel slot setup and 6-channel reorder bits are easy to regress.

## Test and Build Signals

Build signals include `CONFIG_SND_ATIIXP` compilation and clean ALSA API compatibility. Runtime signals include card registration, AC97 codec discovery, playback/capture/S/PDIF PCM open and period interrupts, XRUN handling, proc register reads, suspend/resume restoration, and no IRQ storms during codec probing.
