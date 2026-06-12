# Research: sources/linux/sound/usb/usbaudio.h

## Purpose
This is the central shared header for the ALSA USB audio driver subset. It defines USB ID helpers, the main `struct snd_usb_audio` device state, quirk type identifiers, quirk table payloads, shutdown locking helpers, log macros, and behavior quirk flags.

## Important APIs/Data Structures
`USB_ID()`, `USB_ID_VENDOR()`, and `USB_ID_PRODUCT()` encode/decode VID/PID pairs. `struct snd_usb_audio` holds per-card USB state: device/card pointers, interface table, USB ID, quirk metadata, shutdown/active counters, PCM/endpoint/interface/clock/midi/mixer lists, module-parameter-derived settings, media state, and control-interface associations.

`struct snd_intf_to_ctrl` maps streaming/MIDI interfaces to control interfaces. `enum quirk_type` and `struct snd_usb_audio_quirk` define the payload consumed from the USB ID quirk table. The `QUIRK_FLAG_*` macros define bit flags stored in `chip->quirk_flags`, with matching enum indexes and comments describing behavior.

The header also declares `snd_usb_lock_shutdown()` and `snd_usb_unlock_shutdown()` plus a cleanup-class wrapper for scoped shutdown locking.

## Control Flow
There is no full runtime flow here, but the inline cleanup helpers call the shutdown lock/unlock functions and only unlock when locking succeeded. Quirk type and flag values drive dispatch and conditional behavior in implementation files.

## Dependencies
The header assumes ALSA card/list/mutex/atomic/waitqueue types and USB device/interface types are available through the include context. It forward-declares media types. The quirk flag enum must stay aligned with the flag name table in `quirks.c`.

## Integration Points
Nearly every local USB audio implementation file includes this header to access `struct snd_usb_audio`, logging helpers, USB ID comparisons, quirk records, and behavior flags. The quirk table initializes `struct snd_usb_audio_quirk`; `quirks.c` reads and sets `chip->quirk_flags`; stream, endpoint, mixer, MIDI, media, and power code use the lists and module settings on `struct snd_usb_audio`.

## Risks
Because `struct snd_usb_audio` is shared subsystem state, layout or semantic changes have broad impact. The fixed `MAX_CARD_INTERFACES` bounds interface/control mappings. Quirk flag bit positions are externally meaningful to parsing and debug helpers, so adding a flag requires updating both the enum and name table. The cleanup-class shutdown helper relies on callers using the correct scoped pattern.

## Test/Build Signals
Build signals include successful compilation across all includers and no enum/name mismatches. Runtime signals are broad: stable probe/disconnect behavior, correct quirk flag application, valid interface bookkeeping, and correct shutdown locking in paths that use the helper.
