# Research: sources/linux/sound/pci/cs5535audio/cs5535audio.c

## Purpose

`cs5535audio.c` is the core ALSA PCI driver for CS5535/CS5536 companion-device AC97 audio. It handles PCI probing, AC97 bus and mixer creation, codec register access, IRQ dispatch, and card registration.

## Important APIs and Data Structures

- Module parameters `index`, `id`, `enable`, and `ac97_quirk` expose standard ALSA card selection and AC97 workaround controls.
- `snd_cs5535audio_ids` matches NS CS5535 audio and AMD CS5536 audio PCI IDs.
- `wait_till_cmd_acked()`, `snd_cs5535audio_codec_read()`, and `snd_cs5535audio_codec_write()` implement the controller-specific AC97 command protocol through `ACC_CODEC_CNTL` and `ACC_CODEC_STATUS`.
- `snd_cs5535audio_mixer()` creates an ALSA AC97 bus, AC97 mixer, hardware tuning, and optional OLPC controls.
- `snd_cs5535audio_interrupt()` decodes GPIO, wake, playback BM0, and capture BM1 interrupt status bits.
- `snd_cs5535audio_create()` enables PCI, sets 32-bit DMA, requests regions and IRQ, initializes locks, and records I/O port state.

## Control Flow

Probe allocates a managed `snd_card` with `struct cs5535audio` as private data. Creation enables the PCI device, validates 32-bit DMA, requests BARs, stores BAR0 as an I/O port base, requests a shared IRQ, and enables bus mastering. Mixer creation installs AC97 read/write callbacks, applies OLPC pre-quirks, creates the mixer, tunes hardware, and adds OLPC controls if applicable. PCM creation is delegated to `snd_cs5535audio_pcm()`. Finally probe fills card names, registers the ALSA card, and stores PCI drvdata.

At interrupt time the handler reads `ACC_IRQ_STATUS`. BM0 routes to playback period handling, BM1 routes to capture period handling, and GPIO/wake events are acknowledged by reading `ACC_GPIO_STATUS`.

## Dependencies

This file depends on PCI, I/O port access, IRQ handling, ALSA core/control/PCM/rawmidi, AC97 codec helpers, and `cs5535audio.h` register definitions and shared state. Optional integration with `cs5535audio_pm.c` is enabled by `CONFIG_PM_SLEEP`; optional OLPC helpers are declared or stubbed by the header.

## Integration Points

The file registers `cs5535audio_driver` through `module_pci_driver()`. It passes AC97 state to `cs5535audio_pcm.c`, shares `reg_lock` with PCM DMA programming, calls OLPC quirk hooks around AC97 setup, and installs `snd_cs5535audio_pm` as device PM ops when sleep PM is built.

## Risks

AC97 command read/write loops use short fixed timeouts; slow or wedged hardware only logs errors and may return stale data. Interrupt processing assumes playback/capture substreams are valid when BM interrupts arrive. The driver uses port I/O macros, so BAR type and region request correctness are critical. OLPC GPIO cleanup is wired through `card->private_free`, so mismatched quirk setup/cleanup can affect GPIO ownership.

## Test and Build Signals

Build signals include successful compilation with core, PCM, optional PM, and optional OLPC objects. Runtime signals include PCI probe success for CS5535/CS5536 IDs, AC97 mixer creation without timeout logs, IRQ registration, ALSA card registration, and playback/capture interrupts producing `snd_pcm_period_elapsed()` callbacks.
