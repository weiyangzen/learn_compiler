# Research: sources/linux/sound/usb/6fire/control.c

## Purpose
Implements ALSA mixer controls and device register programming for the 6Fire USB interface, including volume, mute, input routing, digital-thru, sample rate, channel enable, and streaming state.

## Important APIs/data structures
Exports `usb6fire_control_init`, `usb6fire_control_abort`, and `usb6fire_control_destroy`. Uses `struct control_runtime`, `init_data`, rate-to-altsetting/register tables, TLV dB ranges, and `snd_kcontrol_new` descriptors.

## Control flow
Init allocates runtime, installs method pointers, writes startup register data, pushes default mixer state, creates virtual master volume/switch controls with followers, then adds route and capture controls. Put callbacks update runtime state and immediately send comm writes. PCM calls `set_rate`, `set_channels`, and `update_streaming`.

## Dependencies
Depends on ALSA control/TLV APIs, local `comm`, `chip`, and `control` headers, and USB `usb_set_interface` for sample-rate altsetting.

## Integration points
PCM streaming depends on control runtime callbacks to stop/start USB streaming and configure clocks. `chip.c` initializes this after comm, MIDI, and PCM so command transport exists.

## Risks
Register values are reverse-engineered magic constants. Mixer callbacks do not broadly lock runtime fields. Digital-thru changes streaming state and may force a fixed sample-rate index. Partial control creation failures free runtime but existing controls are managed by card teardown.

## Test/build signals
Signals include visible ALSA mixer controls, correct TLV ranges, successful sample-rate changes from PCM prepare, and no comm failures during init register sequence.
