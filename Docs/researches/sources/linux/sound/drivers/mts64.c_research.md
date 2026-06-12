# Research: sources/linux/sound/drivers/mts64.c

## Purpose
`mts64.c` is an ALSA raw MIDI and control driver for the ESI/Ego Systems Miditerminal 4140 parallel-port MIDI interface. It exposes four MIDI outputs, five inputs including SMPTE timecode, and mixer-like controls for SMPTE generation.

## Important APIs/data structures
- `struct mts64` stores the ALSA card, rawmidi device, claimed parport device, input/output port selectors, open count, SMPTE state, and input trigger modes.
- Hardware helpers include `mts64_write_command()`, `mts64_write_data()`, `mts64_read()`, `mts64_probe()`, and `mts64_device_init()`.
- ALSA controls include `SMPTE Playback Switch`, time fields, and FPS enum.
- Rawmidi callbacks are `snd_mts64_rawmidi_open/close()`, output trigger, and input trigger.

## Control flow
Module init registers a platform driver and parport driver. Parport attachment creates a platform device carrying the matched parport. Probe creates an ALSA card, registers and claims an exclusive parport device, probes the Miditerminal command echo behavior, creates rawmidi substreams and controls, initializes the device, and registers the card. Opening the first rawmidi substream sends repeated communication-open commands; closing the last sends close commands. Output trigger drains queued bytes to the selected output port. The parport IRQ callback reads status/data, updates current input port on port status bytes, and forwards data bytes to the triggered ALSA input substream.

## Dependencies
The driver depends on ALSA core/rawmidi/control, Linux parport device callbacks, platform devices, spinlocks, delays, and module parameters for card slots. It requires a parport that supports registration, claiming, status/control/data access, and IRQ callbacks.

## Integration points
It integrates with parport discovery through `struct parport_driver` and with ALSA through a platform card. SMPTE controls live on the RAWMIDI control interface, and the rawmidi substreams are named `Miditerminal 1` through `Miditerminal 4` plus `Miditerminal SMPTE`.

## Risks
`open_count` is not protected in rawmidi open/close, so concurrent opens could race the communication-mode transition. Output port caching writes the command when the port changes, but `current_midi_output_port` is never updated after the write, so the command may be sent for every byte. SMPTE time setters modulo most values by 60, including the frames path that advertises a 0-99 range. Hardware ready polling and probe loops are blocking and can add large delays during module load.

## Test/build signals
Build with the MTS64 driver and parport support enabled. Runtime validation should show platform devices for detected parports, ALSA card registration, four output and five input rawmidi substreams, working MIDI IRQ input, output on each port, and readable/writable SMPTE controls.
