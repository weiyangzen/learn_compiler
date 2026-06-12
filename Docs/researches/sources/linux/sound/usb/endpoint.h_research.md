# Research: sources/linux/sound/usb/endpoint.h

## Purpose
`endpoint.h` defines the public endpoint-management interface for the USB-audio driver and the two endpoint type constants used throughout stream setup.

## Important APIs/data structures
The file defines `SND_USB_ENDPOINT_TYPE_DATA` and `SND_USB_ENDPOINT_TYPE_SYNC`. It declares endpoint lookup/add/open/close, parameter setup, prepare, rate query, compatibility checks, sync linkage, data callbacks, start/stop/suspend/release/free operations, implicit-feedback checks, packet sizing, and pending playback queue submission.

## Control flow
No code executes here, but the declared sequence is: add endpoint during parsing, open during hw_params, set params, prepare before streaming, set callbacks at trigger, start/stop around PCM trigger, close on hw_free, and release/free on disconnect.

## Dependencies
Declarations depend on `struct snd_usb_audio`, `struct audioformat`, `struct snd_pcm_hw_params`, `struct snd_usb_endpoint`, `struct snd_usb_substream`, `struct urb`, and `struct snd_urb_ctx`.

## Integration points
USB-audio PCM code calls most of these functions. `implicit.c` and format parsing supply sync endpoint choices that are later connected through `snd_usb_endpoint_set_sync()`.

## Risks
The callback API passes URBs into PCM logic under different locking contexts, so implementers must honor `in_stream_lock`. `snd_usb_endpoint_stop()` requires later synchronization through `snd_usb_endpoint_sync_pending_stop()` when pending URBs may still complete.

## Test/build signals
Compile-time failures catch endpoint API signature drift. Runtime coverage is visible through PCM open/trigger/close behavior, implicit feedback playback startup, and suspend/resume endpoint reprepare.
