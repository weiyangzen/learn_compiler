# Research: sources/linux/sound/pci/aw2/aw2-alsa.c

## Purpose
`aw2-alsa.c` is the ALSA-facing PCI driver for the Emagic Audiowerk2 card. It probes the Philips SAA7146 PCI device, creates the ALSA card, PCM devices, and capture-route control, and delegates hardware DMA/register operations to `aw2-saa7146.c`.

## Important APIs/Data Structures
The file defines `struct aw2`, embedding `struct snd_aw2_saa7146`, PCI/MMIO state, locks, card pointer, and playback/capture `aw2_pcm_device` arrays. Hardware constraints are in `snd_aw2_playback_hw` and `snd_aw2_capture_hw`. Main callbacks include `snd_aw2_probe`, `snd_aw2_create`, PCM open/prepare/trigger/pointer routines, `snd_aw2_new_pcm`, and capture route control get/put/info functions.

## Control Flow
PCI probe honors module `index`, `id`, and `enable` arrays, creates a managed ALSA card, enables PCI and DMA, maps BAR0, calls `snd_aw2_saa7146_setup`, requests the shared IRQ, initializes locks, creates three PCM devices, and registers the card. Playback/capture prepare computes ALSA period and buffer bytes, initializes SAA7146 DMA registers, and registers `snd_pcm_period_elapsed` callbacks. Trigger callbacks start or stop SAA7146 playback/capture paths under a spinlock. Pointer callbacks convert SAA7146 byte pointers to frames.

## Dependencies
The file depends on Linux PCI, DMA, IRQ, MMIO, and ALSA card/PCM/control APIs. It includes `saa7146.h` for registers and `aw2-saa7146.h` for the hardware abstraction.

## Integration Points
`aw2-saa7146.c` owns setup/free/DMA/interrupt/pointer/input-routing functions. The IRQ handler is registered directly as `snd_aw2_saa7146_interrupt`, with the parent `struct aw2` passed as `dev_id`; the embedded SAA7146 state is first in the structure, which makes the cast usable.

## Risks
The PCI ID matches generic Philips SAA7146 vendor/device values, so card-specific probing relies on context beyond this file. `snd_aw2_new_pcm` return value is not checked by probe. The capture control variable is misspelled `is_disgital`, and `put` reads `ucontrol->value.integer` despite enum info. The embedded-struct IRQ pointer convention is fragile if `struct aw2` layout changes.

## Test/Build Signals
Build signals include module parameters and PCI driver registration. Runtime signals include successful BAR mapping, IRQ request, three PCM devices, fixed 44.1 kHz S16_LE operation, period callbacks on playback/capture, and a working `PCM Capture Route` mixer enum switching GPIO input selection.
