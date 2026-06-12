# Research: sources/linux/sound/usb/fcp.h

## Purpose
`fcp.h` exposes the Focusrite Control Protocol initialization hook to the USB mixer layer.

## Important APIs/data structures
The single declaration is `int snd_fcp_init(struct usb_mixer_interface *mixer);`. It expects a mixer object with a `snd_usb_audio` chip and protocol/device metadata.

## Control flow
The header has no executable flow. A compatible mixer setup path calls `snd_fcp_init()`, and the implementation registers hwdep, notification handling, and optional meter controls.

## Dependencies
It depends on `struct usb_mixer_interface` being declared by mixer-related includes in the including translation unit.

## Integration points
The function connects Focusrite-specific control support to otherwise generic USB-audio mixer initialization.

## Risks
Because this header exposes only one coarse entry point, all device suitability checks must happen in or before `snd_fcp_init()`. Calling it for an unsuitable mixer can fail when the vendor-specific interface is absent.

## Test/build signals
Compilation catches missing mixer declarations or changed function signature. Runtime success is visible via hwdep device registration and the ready log in `fcp.c`.
