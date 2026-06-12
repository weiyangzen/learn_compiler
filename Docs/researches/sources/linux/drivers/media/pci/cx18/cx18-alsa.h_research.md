# Research: sources/linux/drivers/media/pci/cx18/cx18-alsa.h

## Purpose
Defines cx18 ALSA private card state, serialization helpers, and logging macros shared by the cx18 ALSA module files.

## Important APIs/Data Structures
`struct snd_cx18_card` stores the backing V4L2 device, ALSA card, capture ring counters, active capture substream, and a spinlock. `snd_cx18_lock` and `snd_cx18_unlock` serialize against `cx->serialize_lock`. Debug and error macros format messages with the V4L2 device name.

## Control Flow
The inline lock helpers convert the stored V4L2 device to `struct cx18` and take/release `serialize_lock`. Other macros conditionally log based on `cx18_alsa_debug`.

## Dependencies
Depends on `to_cx18`, `struct cx18`, V4L2 device state, ALSA `snd_card`/PCM substream types, and kernel logging.

## Integration Points
Used by `cx18-alsa-main.c` for card state and by `cx18-alsa-pcm.c` to coordinate stream open/close with normal V4L2 file operations.

## Risks
The logging macros assume a local variable named `v4l2_dev` exists, which is brittle. Lock helpers assume `cxsc->v4l2_dev` remains valid for the lifetime of ALSA callbacks.

## Test/Build Signals
Compilation of both cx18 ALSA objects validates macro context. Runtime signals include absence of races between ALSA capture and V4L2 stream operations.
