# Research: sources/linux/sound/usb/usx2y/usbusx2y.c

## Purpose
This file is the legacy USB driver entry point for TASCAM US-122, US-224, and US-428 devices. It creates the initial ALSA card, exposes the firmware/control hwdep device, manages interrupt pipe 4 and async output sequences, and handles probe/disconnect lifecycle.

## Important APIs/Data Structures
It defines module parameters `index`, `id`, `enable`, optional `nrpacks`, the USB ID table, and helper APIs `usx2y_async_seq04_init()` and `usx2y_in04_init()`. Runtime state is in `struct usx2ydev`, especially `in04_urb`, `as04`, `us04`, shared control memory, MIDI list, and PCM synchronization fields.

## Control Flow
`snd_usx2y_probe()` validates IDs, creates the ALSA card, creates the hwdep loader, registers the card, and stores it on the USB interface. Firmware loading later calls the pipe-4 initializers. `i_usx2y_in04_int()` processes control snapshots, wakes poll waiters, starts pending rate-setting URB sequences, sends queued light/volume updates, and resubmits the interrupt URB. Disconnect marks hangup, kills URBs, disconnects MIDI, wakes waiters, and frees the card when closed.

## Dependencies
It depends on ALSA core/rawmidi/PCM APIs, Linux USB APIs, `usx2y.h`, `usbusx2y.h`, `usX2Yhwdep.h`, and shared control definitions.

## Integration Points
The hwdep firmware path in `usX2Yhwdep.c` creates the rest of the ALSA devices after loading. Audio streaming is implemented in `usbusx2yaudio.c`; raw USB PCM in `usx2yhwdeppcm.c`; MIDI devices are managed by snd-usbmidi.

## Risks
Pipe-4 command queuing can drop outgoing commands. Probe initially exposes a partially initialized card until firmware load. Shared state is updated in interrupt context with limited locking. The optional `nrpacks` module parameter strongly affects later PCM behavior.

## Test/Build Signals
Build requires legacy USB MIDI and hwdep symbols. Runtime signals are probe of all supported IDs, firmware load completion, pipe-4 interrupt resubmission, control-surface updates, clean disconnect, and correct behavior for valid/invalid `nrpacks`.
