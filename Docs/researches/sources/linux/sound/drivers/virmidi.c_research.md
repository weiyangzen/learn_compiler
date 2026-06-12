# Research: sources/linux/sound/drivers/virmidi.c

## Purpose

`virmidi.c` implements a dummy ALSA sound card that exposes virtual raw MIDI devices backed by ALSA sequencer clients. It lets applications using `/dev/snd/midi*` communicate with sequencer ports and route MIDI through tools such as `aconnect`.

## Important APIs and Data Structures

- Module parameters `index`, `id`, `enable`, and `midi_devs` configure card instances and the number of virtual MIDI devices per card.
- `struct snd_card_virmidi` stores the ALSA card and up to four `snd_rawmidi` devices.
- `snd_virmidi_probe()` creates and registers one virtual card for a platform device.
- `snd_virmidi_new()` is the key ALSA sequencer/virtual rawmidi helper used to create each device.
- The driver uses a platform driver plus synthetic platform devices, stored in `devices[]`, to instantiate enabled cards.

## Control Flow

Module initialization registers the platform driver and then iterates over `SNDRV_CARDS`. For each enabled slot, it registers a simple platform device. Probe creates a devm-managed ALSA card with private `struct snd_card_virmidi`, caps `midi_devs` at four, creates each virtual raw MIDI device, names the devices and card, registers the card, and stores the card in platform driver data.

If no card successfully registers, initialization unregisters all devices and the platform driver and returns `-ENODEV`. Module exit unregisters every platform device and then the platform driver.

## Dependencies

The file depends on platform devices, ALSA card core, ALSA sequencer kernel APIs, virtual raw MIDI support from `<sound/seq_virmidi.h>`, and standard ALSA init defaults from `<sound/initval.h>`.

## Integration Points

The driver bridges ALSA raw MIDI device nodes to ALSA sequencer clients. It is intentionally hardware-free: all meaningful MIDI routing happens through the sequencer layer after `snd_virmidi_new()` creates the virtual endpoints.

## Risks

The module mutates `midi_devs[dev]` when a value above four is requested, so the effective parameter differs after probe. It does not validate values below one in this file. Because devices are synthetic, failure to set platform driver data after registration is used as the signal that probe failed. Userspace routing must be configured separately; loading the module alone only creates endpoints.

## Test and Build Signals

Build signals include ALSA sequencer and virtual raw MIDI support. Runtime validation should show card registration as `VirMIDI`, creation of one to four raw MIDI devices named `"Virtual Raw MIDI"`, sequencer clients corresponding to those devices, successful routing with `aconnect`, multiple access to a single virtual raw MIDI device, and clean unregister of all platform devices on module removal.
