# Research: sources/linux/include/sound/rawmidi.h

## Purpose
This header defines ALSA's raw MIDI kernel abstraction. It models MIDI input/output devices, substreams, runtime ring buffers, operation callbacks, global registration hooks, kernel read/write helpers, and optional sequencer/proc integration.

## Important APIs/Data Structures
Key constants include `SNDRV_RAWMIDI_DEVICES` and local open/append flags. `struct snd_rawmidi_ops` provides substream open, close, trigger, and drain callbacks. `struct snd_rawmidi_global_ops` provides device register/unregister, sequencer port info, ioctl, and proc read hooks. `struct snd_rawmidi_runtime` stores buffer pointers, availability, xrun count, alignment, wait queue, deferred event work, and private data. `struct snd_rawmidi_substream`, `struct snd_rawmidi_file`, `struct snd_rawmidi_str`, and `struct snd_rawmidi` represent stream endpoints, open file state, per-direction stream lists, and the device. APIs include creation/init/free, op installation, receive/transmit helpers, kernel open/release/read/write, params, drop/drain, and `snd_rawmidi_tie_devices`.

## Control Flow
A driver creates a rawmidi device with input/output substream counts and installs per-stream ops. Userspace or kernel clients open substreams, configure params, trigger input or output, then exchange bytes through runtime buffers. Hardware IRQ or polling paths call receive/transmit helpers, wake waiters, and schedule event work as needed. Release drains or drops buffers and closes hardware callbacks.

## Dependencies
The header includes ALSA UAPI definitions, Linux interrupt, spinlock, waitqueue, mutex, workqueue, and device headers. It includes sequencer device support when `CONFIG_SND_SEQUENCER` is enabled and always includes ALSA info support.

## Integration Points
MPU-401, Sound Blaster MIDI, USB MIDI, virtual MIDI, and other MIDI-capable drivers use this interface. Optional sequencer integration exposes rawmidi devices as sequencer ports, while proc hooks expose diagnostics.

## Risks
Buffer accounting is concurrent between user context, IRQ context, and deferred work. Trigger/drain semantics differ for input and output. Alignment can be byte-stream or UMP-oriented, so consumers must respect `align`. Tied-device numbering uses device-plus-one encoding where zero means unknown.

## Test/Build Signals
Build signals include rawmidi drivers with sequencer enabled and disabled. Runtime signals include rawmidi device creation, open/close balancing, MIDI byte receive/transmit, drain/drop behavior, xrun accounting, sequencer port exposure, and proc diagnostics.
