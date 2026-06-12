# Research: sources/linux/sound/usb/media.h

## Purpose
`media.h` declares the optional Media Controller interface for the USB audio driver. It defines the per-stream and per-mixer media control structures and provides either real function prototypes or no-op inline stubs depending on `CONFIG_SND_USB_AUDIO_USE_MEDIA_CONTROLLER`.

## Important APIs/Data Structures
- `struct media_ctl` holds the media device, one PCM entity, one media interface devnode, an interface link, one pad, and a pipeline object.
- `MEDIA_MIXER_PAD_MAX` defines mixer pad count as one sink plus one source per ALSA PCM stream direction.
- `struct media_mixer_ctl` holds the mixer entity, shared control devnode, interface link, mixer pads, and pipeline object.
- Prototypes cover media device create/delete, stream init/delete, and pipeline start/stop.
- Stub functions return success or do nothing when media-controller support is disabled.

## Control Flow
USB audio code includes this header unconditionally. With media-controller support enabled, calls link to `media.c`. Without it, the same call sites compile to no-ops, so normal ALSA USB audio behavior does not depend on media-controller availability.

## Dependencies
- With media support enabled: `<linux/media.h>`, media device/entity/dev-allocator headers, and ALSA UAPI definitions.
- Types from USB audio sources are referenced through function arguments, especially `struct snd_usb_audio`, `struct snd_usb_substream`, and `struct usb_interface`.
- The real implementation is in `media.c`.

## Integration Points
The header is the compile-time switch point between generic USB audio and media-controller-aware USB audio. It lets stream and device lifecycle code call media hooks without scattering `#ifdef` blocks through every caller.

## Risks
- The include guard uses `#ifndef __MEDIA_H` but does not define `__MEDIA_H`, so repeated inclusion relies on compiler tolerance and surrounding includes rather than a conventional guard.
- Stub behavior makes media-controller failures invisible in configurations where the option is disabled, which is intentional but can hide missing test coverage.
- Structure layout is consumed by `media.c` and USB audio structures that store pointers to these controls.

## Test/Build Signals
Build signals include successful compilation in both configurations: real Media Controller support and stub-only support. Runtime signals with support enabled include media graph entities; with support disabled, ALSA USB audio streams should behave normally and all media hook calls should be inert.
