# Research: sources/linux/sound/usb/caiaq/device.c

## Purpose
Implements the root USB driver for Native Instruments caiaq devices: matching, ALSA card creation, EP1 command transport, device-info discovery, subsystem setup, and disconnect.

## Important APIs/data structures
Defines module params, USB product ID table, EP1 command dispatcher, exported command helpers `snd_usb_caiaq_send_command`, `snd_usb_caiaq_send_command_bank`, audio param and auto-message helpers, and USB driver `snd_usb_driver`.

## Control flow
Probe creates an ALSA card, initializes EP1 input and MIDI output URBs, submits EP1 input, requests device spec, reads USB strings, names the card, performs product-specific setup, then initializes audio, MIDI, optional input, registers the card, and adds controls. EP1 replies update spec/audio ack/control state, dispatch MIDI, or forward input events. Disconnect unregisters input/audio, kills URBs, and frees the card when closed.

## Dependencies
Depends on ALSA card/PCM/initval, USB core, and local audio/midi/control/input headers.

## Integration points
This file coordinates all CAIAQ subsystems. `device.h` exposes command helpers used by audio, MIDI, control, and input code.

## Risks
EP1 is a shared command/reply path; timeouts during spec or audio-param waits abort setup. Product-specific startup writes are magic values. Optional input code changes setup and teardown shape under `CONFIG_SND_USB_CAIAQ_INPUT`.

## Test/build signals
Signals include binding to listed Native Instruments IDs, successful device spec response, ALSA card naming/registration, subsystem init according to spec capabilities, and clean disconnect.
