# Research: sources/linux/sound/usb/quirks.h

## Purpose
This header declares the USB audio quirk layer APIs used by probe, stream parsing, endpoint handling, format parsing, and control-message code. It exposes device-specific behavior without forcing callers to know individual VID/PID workarounds.

## Important APIs/Data Structures
The header forward-declares `struct audioformat`, `struct snd_usb_endpoint`, and `struct snd_usb_substream`, then declares functions that operate primarily on `struct snd_usb_audio`, `struct usb_device`, `struct usb_interface`, and `struct snd_usb_audio_quirk`.

Key APIs are `snd_usb_create_quirk()` for table-driven quirk creation, `snd_usb_apply_interface_quirk()` for alternate-setting filtering, boot quirk hooks, format hooks such as `snd_usb_set_format_quirk()` and `snd_usb_interface_dsd_format_quirks()`, endpoint/control hooks, and quirk flag name/parse helpers.

## Control Flow
The header itself has no control flow. It defines the callable surface that other files use at specific driver stages: early boot/probe, audio interface parsing, PCM format setup, endpoint start, class control-message completion, and quirk flag initialization.

## Dependencies
The declarations require USB and ALSA-related types to be visible from includers or from prior headers. The semantic dependency is on `usbaudio.h` for `struct snd_usb_audio`, `struct snd_usb_audio_quirk`, USB ID helpers, and quirk flag definitions.

## Integration Points
`stream.c` calls interface, format-attribute, and DSD-related quirk helpers while parsing descriptors. Endpoint and PCM setup code use the endpoint-start, format, and mode-selection hooks. Card/probe code uses create and boot quirk APIs. Module parameter handling can use the flag parsing helpers to alter `chip->quirk_flags`.

## Risks
The main risk is contract drift: declarations here must match implementations in `quirks.c` and callers' expectations about ownership and return codes. In particular, callers must know that some boot quirks intentionally return negative values to abort the current probe and that `snd_usb_create_quirk()` can fully handle an interface without standard parsing.

## Test/Build Signals
Compile success confirms prototype consistency. Runtime signals are indirect: devices with table quirks should probe through the appropriate path, and descriptor parsing should observe the interface and format adjustments declared here. There are no tests in the header.
