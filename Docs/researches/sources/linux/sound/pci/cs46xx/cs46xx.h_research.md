# Research: sources/linux/sound/pci/cs46xx/cs46xx.h

## Purpose

`cs46xx.h` is the shared private header for the CS46xx ALSA driver. It defines the hardware register ABI, interrupt/DMA bit fields, legacy BA1 register offsets, MIDI and codec constants, central driver-private structures, and the setup function prototypes used by `cs46xx.c`.

## Important APIs and Data Structures

- Register constants cover BA0 direct registers, BA1 DSP memory/register windows, host interrupt flags, host DMA address/control masks, PCI/function/clock/serial/AC97/MIDI/gameport registers, DSP register IDs, scatter-gather descriptors, DMA request fields, and legacy BA1 playback/capture offsets.
- `CS46XX_MODE_OUTPUT` and `CS46XX_MODE_INPUT` define MIDI UART direction state bits.
- `MAX_NR_AC97`, codec index constants, and mixer SPDIF element constants describe shared codec/mixer limits.
- `struct snd_cs46xx_pcm` stores per-PCM DMA buffer state, hardware control value, frame-to-byte shift, indirect PCM helper state, ALSA substream, DSP PCM channel descriptor, and channel identifier.
- `struct snd_cs46xx_region` describes a named memory/register region with physical base, mapped address, and size.
- `struct snd_cs46xx` is the central card-private object. It stores IRQ, BA0/BA1 addresses and mapped regions, mode, capture state, AC97 bus/codecs, PCI/card/PCM/rawmidi handles, MIDI substreams and control shadows, locks, amplifier and active-control hooks, mixer-init hook, ACPI/EAPD/mmap/suspend/gameport state, and either new-DSP state or compatibility playback state depending on configuration.
- Exported prototypes include `snd_cs46xx_create`, PCM creation routines, mixer/MIDI/start-DSP/gameport setup, and the PM ops declaration.

## Control Flow

The header itself has no executable control flow. It shapes runtime flow by defining the state and constants that implementation files use. `cs46xx.c` allocates `struct snd_cs46xx` as card private data, then calls the declared setup functions in sequence. Conditional members under `CONFIG_SND_CS46XX_NEW_DSP` change which fields are available for DSP-backed PCM routing; the non-DSP branch provides compatibility playback state.

## Dependencies

The header includes ALSA PCM, indirect PCM, rawmidi, and AC97 codec headers. It also includes `cs46xx_dsp_spos.h`, so the new-DSP structure fields and DSP channel descriptors are visible to users of this header. Its constants are tightly coupled to CS46xx hardware register layout and to the compilation choices visible in `cs46xx.c` and the CS46xx Makefile.

## Integration Points

`cs46xx.c` uses this header for module probe setup and card-private access. The Makefile ensures `cs46xx.o` is built with the implementation object that provides the declared setup functions, and optionally with DSP objects when `CONFIG_SND_CS46XX_NEW_DSP` is enabled. ALSA subsystems integrate through the stored card, PCM, rawmidi, AC97, and gameport pointers in `struct snd_cs46xx`.

## Risks

- This header is a dense hardware ABI surface. Incorrect register constants or bit masks can break initialization, interrupts, DMA, MIDI, AC97, or DSP routing across multiple implementation files.
- Conditional structure layout depends on `CONFIG_SND_CS46XX_NEW_DSP`; all users must be compiled with consistent configuration.
- `struct snd_cs46xx` mixes many ownership domains: PCI resources, ALSA devices, rawmidi state, AC97 state, DSP state, callbacks, and PM storage. Lifetime rules are not expressed by the type system.
- The duplicated `CS46XX_DSP_CAPTURE_CHANNEL` definition is harmless when identical, but it is a maintenance hazard if one copy changes.

## Test and Build Signals

There are no tests in this header. Build signals are successful compilation of `cs46xx.c` and the composite CS46xx module with this header, plus successful resolution of all declared setup functions. Runtime signals are indirect: probe can allocate and initialize `struct snd_cs46xx`, setup functions agree on register constants and structure layout, and suspend/resume uses the declared PM ops when enabled.
