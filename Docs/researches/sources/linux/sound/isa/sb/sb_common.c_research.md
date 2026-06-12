# Research: sources/linux/sound/isa/sb/sb_common.c

## Purpose
This file provides shared low-level Sound Blaster DSP routines for command I/O, byte reads, reset/version probing, hardware classification, IRQ/DMA/resource allocation, and `struct snd_sb` allocation. It is the base layer used by SB8, SB16, and related clone drivers.

## Important APIs/data structures
- Exported functions: `snd_sbdsp_command()`, `snd_sbdsp_get_byte()`, `snd_sbdsp_reset()`, and `snd_sbdsp_create()`.
- Internal helpers: `snd_sbdsp_version()` and `snd_sbdsp_probe()`.
- `BUSY_LOOPS` bounds polling for DSP command/status readiness.
- `struct snd_sb` receives initialized locks, port, IRQ, DMA channels, hardware type, card pointer, version, and name.

## Control flow
Creation allocates the chip with device-managed memory, initializes locks, registers the IRQ handler, reserves the I/O region except for ALS4000, requests ISA DMA channels when configured, sets card/hardware fields, then probes the DSP. Probing resets the DSP, asks for the version, maps major/minor versions to SB hardware identifiers when `SB_HW_AUTO` is used, builds the human-readable chip name, and stores the packed version.

## Dependencies
The code uses Linux I/O port access, delay helpers, IRQ registration, device-managed allocation/resources, ISA DMA request helpers, ALSA core, and `sound/sb.h` register/macros. It also exports mixer functions implemented in `sb_mixer.c` as part of the common SB module linkage.

## Integration points
Card-level drivers call `snd_sbdsp_create()` with their desired base port, IRQ handler, DMA channels, and hardware mode. The returned `struct snd_sb` is passed to PCM, mixer, MIDI, CSP, and synth setup layers. `card->sync_irq` is set to the SB IRQ to coordinate card teardown and synchronization.

## Risks
Polling loops are fixed-count and hardware timing dependent. Hardware classification only recognizes expected DSP major versions unless a clone-specific hardware type was supplied. DMA16 validation disables invalid non-ALS100 16-bit DMA values by setting `dma16 = -1`, affecting duplex capabilities. ALS4000 skips normal port/DMA allocation in this helper, so callers must understand that special case.

## Test/build signals
Success is indicated by DSP reset returning `0xaa`, a valid version read, a populated `Sound Blaster <type>` name, and successful managed IRQ/DMA/port reservations. Failure modes log port, IRQ, DMA, and timeout errors.
