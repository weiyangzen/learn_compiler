# Research: sources/linux/sound/usb/midi2.h

## Purpose
`midi2.h` declares the USB MIDI 2.0 integration API for the ALSA USB audio driver and provides compile-time fallback stubs. When MIDI 2.0 support is disabled, creation transparently delegates to the MIDI 1.0 helper and the MIDI 2.0 lifecycle hooks become no-ops.

## Important APIs/Data Structures
- `snd_usb_midi_v2_create()` creates MIDI 2.0 UMP devices or falls back to MIDI 1.0.
- `snd_usb_midi_v2_suspend_all()`, `snd_usb_midi_v2_resume_all()`, `snd_usb_midi_v2_disconnect_all()`, and `snd_usb_midi_v2_free_all()` manage all MIDI 2.0 instances on a USB audio card.
- The disabled-configuration inline `snd_usb_midi_v2_create()` calls `__snd_usbmidi_create()` with `chip->card`, `chip->midi_list`, and `chip->num_rawmidis`.
- The header includes `midi.h` so the fallback path has the MIDI 1.0 constructor declaration.

## Control Flow
USB audio MIDI setup can call `snd_usb_midi_v2_create()` regardless of kernel configuration. If `CONFIG_SND_USB_AUDIO_MIDI_V2` is enabled, the call links to `midi2.c`; otherwise the inline function constructs a MIDI 1.0 rawmidi device. Suspend, resume, disconnect, and free hooks follow the same compile-time split.

## Dependencies
- `struct snd_usb_audio`, `struct usb_interface`, and `struct snd_usb_audio_quirk` from USB audio code.
- MIDI 1.0 helper declarations from `midi.h`.
- Real implementation depends on ALSA UMP and USB MIDI 2.0 support in `midi2.c`.

## Integration Points
This header is the compatibility layer that lets the USB audio core prefer MIDI 2.0 support while preserving existing MIDI 1.0 behavior in disabled builds. It also centralizes the per-card rawmidi numbering handoff through `chip->num_rawmidis`.

## Risks
- Disabled builds silently use MIDI 1.0 even for MIDI 2.0-capable devices.
- Lifecycle stubs are no-ops when disabled, so callers must not expect MIDI 2.0-specific cleanup in that configuration.
- Fallback relies on `chip->midi_list` and `chip->num_rawmidis` being initialized by the generic USB audio card setup.

## Test/Build Signals
Build signals include successful compilation with `CONFIG_SND_USB_AUDIO_MIDI_V2=y/m` and with it disabled. Runtime signals are either UMP devices plus active MIDI 2.0 lifecycle handling, or standard rawmidi devices through the MIDI 1.0 fallback path.
