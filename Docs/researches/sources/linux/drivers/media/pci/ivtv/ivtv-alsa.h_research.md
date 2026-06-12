# Research: sources/linux/drivers/media/pci/ivtv/ivtv-alsa.h

## Purpose
This header defines shared state and helper macros for the ivtv ALSA capture module. It connects ALSA card/PCM callbacks to the underlying ivtv V4L2 device and stream serialization lock.

## Important APIs/Data Structures
`struct snd_ivtv_card` stores the parent `v4l2_device`, ALSA `snd_card`, capture progress counters, current capture substream, and a spinlock. `snd_ivtv_lock()` and `snd_ivtv_unlock()` serialize ALSA operations with ivtv's `serialize_lock`. Debug and logging macros use `ivtv_alsa_debug`.

## Control Flow
The module setup allocates `struct snd_ivtv_card` and stores it in `itv->alsa` and ALSA private data. PCM open/close/prepare/pointer operations use this object to coordinate stream state and report ALSA buffer progress.

## Dependencies
The header assumes ivtv core definitions, especially `to_ivtv()` and `struct ivtv::serialize_lock`, are available to including C files. It forward-declares `struct snd_card` and uses ALSA PCM substream pointers through the structure.

## Integration Points
It is included by both `ivtv-alsa-main.c` and `ivtv-alsa-pcm.c`, providing the common state contract for card lifecycle and PCM operation.

## Risks
Logging macros reference a local `v4l2_dev` variable name, so callers must have that identifier in scope. The spinlock protects pointer reporting, while the ivtv mutex protects stream operations; mixing them incorrectly can introduce races or lock ordering issues.

## Test/Build Signals
Build signals include successful inclusion alongside ivtv driver headers. Runtime signals include valid `itv->alsa` state, serialized PCM open/close operations, useful debug output when enabled, and stable ALSA capture pointer reporting.
