# Research: sources/linux/sound/pci/ymfpci/ymfpci.h

## Purpose

`ymfpci.h` is the shared private header for the Yamaha DS-1 ALSA driver. It defines MMIO and PCI config register constants, legacy routing bits, DSP memory sizes, hardware bank layouts, voice/PCM state structures, saved-register lists, the main `struct snd_ymfpci`, and cross-file function prototypes.

## Important APIs and Data Structures

- `YMFREG()` and the `YDSXGR_*` constants name DSXG MMIO registers for interrupts, AC'97, SPDIF, GPIO, DSP download, control-bank bases, mixer volumes, capture formats, and instruction RAM.
- `PCIR_DSXG_*`, `YMFPCI_LEGACY_*`, and `YMFPCI_LEGACY2_*` define PCI config routing for legacy SB/FM/MPU/gameport features.
- `struct snd_ymfpci_playback_bank`, `snd_ymfpci_capture_bank`, and `snd_ymfpci_effect_bank` model the hardware control-bank formats written into DMA memory.
- `struct snd_ymfpci_voice` tracks one of 64 playback voices and its current owner/interrupt callback.
- `struct snd_ymfpci_pcm` stores per-substream runtime state for playback, capture, routing, period accounting, and bank selection.
- `struct snd_ymfpci` is the per-card object, containing MMIO mapping, DMA work/control banks, voices, AC'97, PCM devices, controls, timer, firmware, locks, wait queues, and saved PM state.
- Prototypes expose core creation, gameport free, PCM constructors, mixer, timer, and PM ops across `ymfpci.c` and `ymfpci_main.c`.

## Control Flow

The header has no standalone runtime flow. It provides the shared contract used by `ymfpci.c` to call into `ymfpci_main.c`, and by `ymfpci_main.c` to lay out DMA control banks exactly as the hardware DSP expects.

## Dependencies

The header depends on ALSA PCM, rawmidi, AC'97 codec, timer types, and Linux gameport definitions. It conditionally defines `SUPPORT_JOYSTICK` when gameport support is reachable. Hardware dependencies are the Yamaha DSXG register map and the exact little-endian control-bank ABI.

## Integration Points

It bridges the PCI front end and core implementation. The saved-register arrays are used by PM code; the function prototypes are used by probe and subdevice setup; and the structures are shared across PCM, mixer, timer, firmware, interrupt, and gameport paths.

## Risks

Control-bank structure layout and endianness are hardware ABI; field reordering or type changes can break playback/capture. Saved-register lists must include all registers needed for suspend/resume but avoid invalid chip-specific PCI config accesses. The main structure contains many cross-subsystem pointers, so lifecycle mistakes can affect firmware release, AC'97 teardown, PCM controls, or IRQ synchronization. Register constants are untyped offsets, making accidental use of a PCI config constant as MMIO or vice versa possible.

## Test and Build Signals

Build signals include successful compilation of both YMFPCI source files and static assertions for saved PCI register counts. Runtime signals include correct DMA bank initialization, voice allocation across 64 voices, PM save/restore of all listed registers, and successful use of declared constructors from the probe file.
