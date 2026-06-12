# Research: sources/linux/sound/pci/lola/lola.h

## Purpose

`lola.h` is the shared internal contract for the Digigram Lola PCIe driver. It defines BAR register offsets, codec verbs, widget capability helpers, device state structures, register access macros, and cross-file function prototypes.

## Important APIs and Data Structures

- Register constants cover BAR0 HD-audio-like controller state, CORB/RIRB, stream descriptor registers, and BAR1 Digigram DSP, stream, mixer, peak meter, and board registers.
- `struct lola` is the central card object: ALSA card and PCI device, BAR mappings, locks, CORB/RIRB state, PCM streams, pins, clock widget, mixer widget, hardware limits, and runtime flags.
- `struct lola_stream`, `struct lola_pcm`, `struct lola_pin`, `struct lola_clock_widget`, and `struct lola_mixer_widget` hold parsed hardware topology and runtime state.
- Macros such as `lola_readl`, `lola_writel`, and `lola_dsd_read/write` standardize MMIO access.
- Prototypes expose codec command, PCM, clock, mixer, and proc helpers across the split driver.

## Control Flow

The core probe code includes this header first to initialize the shared `struct lola`; parsing functions populate pins, streams, clock, and mixer fields. Runtime paths then use those cached fields to constrain PCM setup, send codec verbs, manipulate DSD registers, and create mixer controls.

## Dependencies

The header depends on Linux/ALSA types supplied by including C files, including `struct snd_card`, `struct pci_dev`, `struct snd_pcm_substream`, `struct snd_dma_buffer`, spinlocks, mutexes, and MMIO helpers. Its constants encode a hardware/firmware ABI with the Lola controller.

## Integration Points

All Lola C files integrate through this header. `lola.c` owns probe, interrupts, and codec command transport; `lola_pcm.c` consumes stream structures and DSD macros; `lola_clock.c` uses clock verbs and sample-clock arrays; `lola_mixer.c` uses pin and mixer structures; `lola_proc.c` uses the same verbs for diagnostics.

## Risks

Register offsets and bit masks are hardware ABI values; mistakes can corrupt DMA descriptors, miss interrupts, or program the mixer matrix incorrectly. Array bounds are fixed at 16 streams, 32 mixer dimensions, and 48 clocks, so probe validation must keep parsed hardware counts within these limits.

## Test and Build Signals

Successful compilation of the Lola object set validates that declarations match their definitions. Runtime probe logs showing valid DEVER, codec vendor, stream counts, pins, clock, and mixer capabilities indicate that the constants and structures match the device.
