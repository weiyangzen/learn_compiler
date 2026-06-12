# Research: sources/linux/sound/core/rawmidi.c

Purpose

This file implements the ALSA RawMIDI midlayer: device discovery and registration, character-device file operations, kernel-client open/read/write helpers, stream buffer management, timestamp framing, proc reporting, and OSS minor mapping support. It is the central bridge between low-level RawMIDI driver callbacks and both userspace `/dev/snd/midi*` access and in-kernel consumers.

Important APIs/Data Structures

- Exported lifecycle and driver APIs include `snd_rawmidi_new`, `snd_rawmidi_init`, `snd_rawmidi_free`, and `snd_rawmidi_set_ops`.
- Exported stream APIs include `snd_rawmidi_kernel_open`, `snd_rawmidi_kernel_release`, `snd_rawmidi_kernel_read`, `snd_rawmidi_kernel_write`, `snd_rawmidi_receive`, `snd_rawmidi_transmit_peek`, `snd_rawmidi_transmit_ack`, `snd_rawmidi_transmit`, `snd_rawmidi_transmit_empty`, `snd_rawmidi_proceed`, `snd_rawmidi_input_params`, `snd_rawmidi_output_params`, `snd_rawmidi_drain_input`, `snd_rawmidi_drain_output`, and `snd_rawmidi_drop_output`.
- Core state comes from ALSA RawMIDI structures declared in `<sound/rawmidi.h>`: `struct snd_rawmidi`, `struct snd_rawmidi_str`, `struct snd_rawmidi_substream`, `struct snd_rawmidi_file`, `struct snd_rawmidi_params`, `struct snd_rawmidi_status32`, and `struct snd_rawmidi_status64`.
- `snd_rawmidi_f_ops` wires open, release, read, write, poll, ioctl, compat ioctl, and llseek handlers into the ALSA minor device.
- Module parameters `midi_map` and `amidi_map` control OSS RawMIDI device-number mapping.

Control Flow

Module init calls `snd_ctl_register_ioctl`/compat registration for RawMIDI control ioctls, and module exit unregisters those hooks. Device creation flows through `snd_rawmidi_new` into `snd_rawmidi_init`, substream allocation, ALSA device registration, proc setup, and optional sequencer-device attachment. User open resolves the card/device/substream, applies stream direction and subdevice selection, locks card power state, opens requested input/output substreams via driver callbacks, and stores `snd_rawmidi_file` in `file->private_data`. Reads consume from input runtime buffers after `snd_rawmidi_receive` fills them from hardware callbacks; writes copy user data into output runtime buffers and trigger driver transmit callbacks. Ioctls cover info, params, status, drain/drop, preferred subdevice, protocol version, next-device enumeration, and UMP passthrough where supported.

Dependencies

This file depends on ALSA core services from `<sound/core.h>`, RawMIDI definitions from `<sound/rawmidi.h>`, proc reporting from `<sound/info.h>`, control ioctl registration from `<sound/control.h>`, ALSA minors from `<sound/minors.h>`, and UMP support from `<sound/ump.h>`. Kernel dependencies include mutexes, waits, scheduling/signal handling, nospec indexing, memory allocation, mm helpers, and module infrastructure. With `CONFIG_COMPAT`, it includes `rawmidi_compat.c` directly.

Integration Points

- Low-level card drivers provide stream operations through `snd_rawmidi_set_ops`; this midlayer invokes those callbacks for open, close, trigger, drain, and parameters.
- ALSA device registration exposes RawMIDI minors using `snd_register_device` and removes them through the disconnect path.
- Control ioctls call `snd_rawmidi_control_ioctl` so control devices can enumerate and query RawMIDI devices.
- The sequencer layer can attach RawMIDI devices as sequencer devices during registration.
- Proc output reports card/device/substream names and stream availability when `CONFIG_SND_PROC_FS` is enabled.

Risks

The main risk areas are ring-buffer accounting, blocking wait interruption, user-copy error handling, and races between file operations, disconnect, and low-level callbacks. Timestamp framing introduces alignment and size constraints distinct from byte-stream MIDI. UMP passthrough paths must preserve protocol assumptions and not expose unsupported ioctls to legacy streams. Parameter changes must respect active streams and avoid buffer reallocation races.

Test/Build Signals

Build coverage requires `CONFIG_SND_RAWMIDI` and should also exercise `CONFIG_COMPAT`, `CONFIG_SND_PROC_FS`, and UMP-enabled configurations. Runtime signals include successful registration of RawMIDI ALSA minors, passing RawMIDI ioctl enumeration, blocking and nonblocking read/write behavior, poll readiness, drain/drop behavior, and data integrity through `snd_rawmidi_receive`/transmit helper paths.
