# Research: sources/linux/sound/usb/mixer_quirks.h

## Purpose

`mixer_quirks.h` declares the public quirk hooks shared between the generic USB-audio mixer code, stream/setup code, and `mixer_quirks.c`.

## Important APIs/Data Structures

- `snd_usb_mixer_apply_create_quirk(struct usb_mixer_interface *mixer)` adds device-specific controls during mixer creation.
- `snd_emuusb_set_samplerate(struct snd_usb_audio *chip, unsigned char samplerate_id)` updates EMU USB sample-rate extension controls.
- `snd_usb_mixer_rc_memory_change(struct usb_mixer_interface *mixer, int unitid)` handles class memory-change notifications for remote/jack quirks.
- `snd_usb_mixer_fu_apply_quirk(struct usb_mixer_interface *mixer, struct usb_mixer_elem_info *cval, int unitid, struct snd_kcontrol *kctl)` adjusts generic feature-unit controls.
- `snd_usb_mixer_resume_quirk(struct usb_mixer_interface *mixer)` applies device-level resume quirks.

## Control Flow

The header itself has no runtime flow. Its include guard exposes the quirk entry points so generic mixer construction can call the create hook, feature-unit parsing can call the feature-unit hook per control, remote-memory notifications can reach the Sound Blaster path, resume can run device fixups, and EMU setup code can update the samplerate extension unit.

## Dependencies

The declarations depend on forward-visible USB-audio mixer types: `struct usb_mixer_interface`, `struct snd_usb_audio`, `struct usb_mixer_elem_info`, and `struct snd_kcontrol`. Those concrete definitions are supplied by including translation units such as `mixer.c`, `quirks.c`, and `mixer_quirks.c`.

## Integration Points

This header is included by `mixer.c`, `quirks.c`, `mixer_quirks.c`, and device-specific mixer code that needs the shared quirk surface. It is the stable boundary between generic USB-audio parsing and the vendor-specific logic implemented in `mixer_quirks.c`.

## Risks

Because this header exposes cross-module hooks, signature changes must be synchronized with generic mixer and quirk callers. The declarations use incomplete struct types, so compile failures can be indirect if include order stops providing the needed type declarations before this header is parsed.

## Test/Build Signals

Successful build of the USB-audio driver confirms all declarations match their definitions and call sites. Runtime signals come from the implementation files: quirk controls appear during mixer creation, feature-unit controls receive adjusted names or TLVs, resume hooks run without errors, and EMU samplerate changes notify the relevant mixer element.
