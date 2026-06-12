# Research: sources/linux/sound/usb/quirks-table.h

## Purpose
This header is the USB audio driver's device ID quirk table fragment. It is intended to be included inside a `struct usb_device_id` array and maps vendor/product/interface matches to `struct snd_usb_audio_quirk` payloads. Its role is declarative: it tells probe code which devices need ignored interfaces, fixed audio formats, fixed MIDI endpoint layouts, composite handling, standard mixer creation, or vendor-specific matching instead of pure USB Audio Class descriptor parsing.

## Important APIs/Data Structures
The file defines table-building macros rather than functions. `USB_DEVICE_VENDOR_SPEC()` matches vendor/product pairs only when the probed interface is vendor-specific, while `USB_AUDIO_DEVICE()` matches vendor/product pairs with an audio-control interface. `QUIRK_DRIVER_INFO` stores a pointer to a compound-literal `struct snd_usb_audio_quirk` in `driver_info`.

The quirk data macros build `struct snd_usb_audio_quirk` initializers. `QUIRK_DATA_IGNORE`, `QUIRK_DATA_STANDARD_AUDIO`, `QUIRK_DATA_STANDARD_MIDI`, and `QUIRK_DATA_STANDARD_MIXER` identify simple interface actions. `QUIRK_DATA_COMPOSITE` starts an embedded quirk array terminated by `QUIRK_COMPOSITE_END`. `QUIRK_DATA_AUDIOFORMAT` embeds a fixed `struct audioformat`, and MIDI endpoint macros embed `struct snd_usb_midi_endpoint_info` records.

Large helper macros such as `YAMAHA_DEVICE`, `YAMAHA_INTERFACE`, `QUIRK_RME_DIGIFACE`, and `QUIRK_AF16RIG` reduce repeated table entries while still expanding to normal USB ID rows.

## Control Flow
There is no runtime control flow in this header. The include context consumes the emitted array entries during USB driver matching. When a device row matches, core probe code reads `driver_info`, treats it as a `struct snd_usb_audio_quirk`, and dispatches the declared quirk type through the logic in `quirks.c`.

Composite entries add a second level of interpretation: `quirks.c` iterates the embedded array, applies each interface action, then claims any remaining listed interfaces. Fixed audioformat entries bypass descriptor-derived stream format construction and feed the supplied `struct audioformat` to stream creation.

## Dependencies
The table assumes definitions from USB core headers, ALSA PCM format/rate macros, and the local USB audio model: `struct snd_usb_audio_quirk`, `struct audioformat`, quirk type enum values, `USB_ID()`, and MIDI endpoint info. Because the file is an include fragment, it also depends on being included after these symbols are available.

## Integration Points
The primary integration point is the USB audio driver's ID table. Its `driver_info` values are consumed by probe-time quirk creation in `snd_usb_create_quirk()` and by boot/interface quirk paths that use the same USB IDs. The fixed audioformat records integrate with `snd_usb_add_audio_stream()` and endpoint registration, while MIDI quirk records integrate with the MIDI creation helpers.

Vendor-specific rows are also a boundary with generic USB class matching: they prevent a vendor-specific device from falling through to standard class parsing until a targeted quirk has been selected.

## Risks
The table is large and manually curated, so VID/PID conflicts and stale hardware assumptions are the central risks. Fixed `audioformat` entries can expose invalid channel counts, rates, endpoint addresses, or sync endpoint relationships if the hardware firmware changes. Composite entries can claim or ignore the wrong interface, which may hide unrelated USB functions.

The use of compound literals through `driver_info` is intentional in this kernel table context but makes the include order and object lifetime assumptions important. Macro-heavy definitions also make review difficult because small field mistakes expand into many device entries.

## Test/Build Signals
Build signals are compile-time: every table entry must type-check in the including USB ID array, and every quirk type must correspond to a handler in `quirks.c`. Runtime signals are probe logs, successful interface claiming, ALSA PCM/MIDI node creation, and absence of descriptor parsing errors for affected devices. There are no standalone tests in this file.
