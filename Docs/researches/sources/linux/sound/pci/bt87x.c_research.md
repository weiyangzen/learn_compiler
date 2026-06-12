# Research: sources/linux/sound/pci/bt87x.c

## Purpose

`bt87x.c` implements the ALSA PCI capture driver for Brooktree Bt878/Bt879 audio functions. It exposes analog and/or digital capture PCM devices depending on board identity, builds Bt87x RISC DMA programs for scatter-gather capture, handles shared PCI interrupts, and provides analog capture mixer controls.

## Important APIs/Data Structures

- Module parameters are `index`, `id`, `enable`, `digital_rate`, and `load_all`.
- `struct snd_bt87x_board` describes board-specific digital rate, digital format bits, and whether analog or digital input is absent.
- `snd_bt87x_boards` contains generic, analog-only, Osprey, and AVPhone board profiles.
- `struct snd_bt87x` stores ALSA/PCI state, MMIO base, IRQ, register lock, open-state bit, active substream, RISC DMA buffer, line/period geometry, cached control and interrupt-mask registers, current DMA line, and PCI parity error count.
- Register and bit macros define interrupt, control, packet length, RISC start/count, FIFO, analog source/gain, digital format, and RISC instruction encodings.
- PCM callbacks are collected in `snd_bt87x_pcm_ops`.
- Mixer controls are `Capture Volume`, `Capture Boost`, and `Capture Source`.
- PCI ID tables include an allowlist (`snd_bt87x_ids`), a denylist for DVB/no-audio cards, and optional default IDs used when `load_all` is set.

## Control Flow

Module init optionally replaces the ID table with wildcard Bt878/Bt879 IDs when `load_all` is enabled, then registers the PCI driver. Probe detects the board from the explicit ID table or `snd_bt87x_detect_card()`, allocates an ALSA card, enables PCI/MMIO/IRQ in `snd_bt87x_create()`, copies board configuration, and creates digital and/or analog capture PCM devices. Analog-capable boards also receive capture volume, boost, and source controls.

PCM open enforces one active substream with `opened`, chooses digital or analog runtime constraints, and stores the active substream. `hw_params` calls `snd_bt87x_create_risc()` to allocate/build a RISC program whose instructions write each period into the ALSA scatter-gather buffer and generate period IRQs. `prepare` programs analog decimation and sample width. Trigger start writes the RISC start address, packet length, interrupt mask, and enables FIFO/RISC/audio capture. Trigger stop disables capture, masks interrupts, and acknowledges pending interrupt bits.

The interrupt handler reads `REG_INT_STAT`, masks it with the cached interrupt mask, acknowledges relevant bits, handles FIFO/RISC/PCI errors, advances or corrects `current_line` from RISC status bits, and calls `snd_pcm_period_elapsed()` for capture progress.

## Dependencies

This file depends on Linux PCI, MMIO, IRQ, bit operations, module, and slab facilities plus ALSA core, PCM, PCM params, control, and initval APIs. It uses PCI status helpers to clear/report parity and abort errors.

## Integration Points

- Registers as a PCI driver using explicit Bt878/Bt879 audio-function IDs, with wildcard probing only under `load_all`.
- Uses ALSA managed card allocation and managed PCI/IRQ/MMIO resources.
- Connects Bt87x RISC DMA to ALSA scatter-gather PCM buffers via `snd_pcm_sgbuf_get_addr()`.
- Uses the board table to select digital fixed-rate capture, analog rate constraints, input availability, and digital format bits.
- Analog mixer controls directly update the cached `REG_GPIO_DMA_CTL` value.

## Risks

The driver intentionally avoids known no-audio DVB cards unless `load_all` forces broader probing, so incorrect board detection can bind to devices carrying non-audio data. Only one substream can be open at a time; analog and digital devices share hardware state. RISC program sizing and period geometry must stay within `MAX_RISC_SIZE` and Bt87x packet limits. Interrupt recovery assumes one recorded line per RISC IRQ and corrects skipped interrupts from four-bit status, which can still lose precision under heavy interrupt loss. Repeated parity errors disable parity-related interrupts after a threshold.

## Test/Build Signals

Build signals include successful compilation with ALSA PCM/control and PCI support. Runtime signals include correct allowlist/denylist behavior, creation of only the supported analog/digital PCM devices, valid capture at board-specific digital rates, analog rate constraint acceptance from the Bt87x clock divisor, period interrupts during capture, mixer controls updating MMIO state, and no RISC/FIFO/PCI error spam during sustained recording.
