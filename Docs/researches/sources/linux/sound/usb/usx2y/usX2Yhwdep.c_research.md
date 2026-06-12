# Research: sources/linux/sound/usb/usx2y/usX2Yhwdep.c

## Purpose
This file implements the legacy US-X2Y hardware-dependent ALSA device used for firmware/FPGA loading and US-428 control-surface shared-memory access. It transitions the device from loader state to initialized ALSA audio/MIDI state after userspace provides firmware images.

## Important APIs/Data Structures
The exported API is `usx2y_hwdep_new()`. It defines hwdep callbacks for DSP status, DSP load, mmap, and poll. It uses `struct us428ctls_sharedmem` for control snapshots and outgoing lamp/volume commands, and `struct usx2ydev` for device state.

## Control Flow
`usx2y_hwdep_new()` allocates a hwdep device, installs callbacks, allocates shared memory, and initializes the first snapshot cursor. `snd_usx2y_hwdep_dsp_status()` reports device type and readiness. `snd_usx2y_hwdep_dsp_load()` copies a userspace firmware image, switches interface 0 to altsetting 1, bulk-writes the image, and on DSP index 1 initializes async/control URBs, creates MIDI/PCM/hwdep PCM devices, registers the card, and marks the chip initialized. mmap and poll expose control-surface state once initialized.

## Dependencies
It depends on ALSA hwdep, PCM, memalloc, USB bulk/control APIs, legacy US-X2Y headers, `snd_usbmidi_create()`, `usx2y_audio_create()`, and `usx2y_hwdep_pcm_new()`.

## Integration Points
`snd_usx2y_probe()` creates only this loader hwdep initially. Successful DSP load creates the rest of the ALSA devices. Interrupt pipe 4 in `usbusx2y.c` updates the shared memory that mmap/poll expose to userspace.

## Risks
The hwdep interface multiplexes firmware loading and control mmap, with comments noting the design compromise. Userspace firmware size is trusted enough to send as one bulk message. Device readiness and mmap availability depend on correct chip status bits.

## Test/Build Signals
Build requires hwdep and USB MIDI symbols. Runtime validation includes firmware loader operation, card registration after index-1 load, mmap size checks, poll wakeups on control changes, and no leaks when DSP load fails mid-sequence.
