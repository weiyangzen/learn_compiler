# Research: sources/linux/sound/usb/mixer_scarlett.c

## Purpose

`mixer_scarlett.c` implements first-generation Focusrite Scarlett and Focusrite Forte mixer quirks. It creates ALSA controls for vendor routing, matrix mixer gains, output volumes/mutes, clock source/sync status, input impedance/pad/gain switches, and Forte-specific input controls.

## Important APIs/Data Structures

- `struct scarlett_mixer_elem_enum_info` describes enum ranges, dynamic source-name offsets, and static option names.
- `struct scarlett_mixer_control` describes one model-level control request by number, type, and display name.
- `struct scarlett_device_info` captures each device's matrix dimensions, input/output counts, routing support, enum layouts, initial mux values, and controls array.
- `add_new_ctl()` allocates `usb_mixer_elem_info`, fills control ID/index/value type/channel metadata, attaches enum private data, creates an ALSA kcontrol, and registers it.
- `scarlett_controls_create_generic()` creates common master/output/input controls from a `scarlett_device_info`.
- `snd_scarlett_controls_create()` and `snd_forte_controls_create()` are the exported entry points used by `mixer_quirks.c`.

## Control Flow

For Scarlett devices, `snd_scarlett_controls_create()` rejects non-UAC2 mixers, selects model data by USB ID, creates generic controls, adds one matrix route enum per matrix input, adds one gain control per matrix input/output crossing, adds capture-source route controls, creates sample clock source and sync-status controls, and initializes the sample rate to 48 kHz with a class request.

For Forte, `snd_forte_controls_create()` selects `forte_info`, creates generic output and input controls, adds matrix route and gain controls using Forte's smaller dimensions and offset layout, and adds clock sync status. Forte input gain/source/HPF/phantom/phase/pad controls use custom `UAC2_CS_MEM` transfers through `forte_set_ctl_value()` and maintain cached values because reads may not be supported.

Control callbacks fall into families: Scarlett volume callbacks read/write signed mixer values with a user-facing `SND_SCARLETT_LEVEL_BIAS`, switch callbacks invert mute logic, enum callbacks translate between hardware start offsets and ALSA enum indexes, dynamic enum info generates labels such as PCM, Analog, SPDIF, ADAT, and Mix, and meter callbacks read volatile sync status.

## Dependencies

The file depends on ALSA control/TLV APIs, USB Audio Class 2 request constants, `snd_usb_get_cur_mix_value()` and `snd_usb_set_cur_mix_value()` from the generic mixer layer, `snd_usb_ctl_msg()`, `snd_usb_ctrl_intf()`, and USB IDs routed from `mixer_quirks.c`. It includes `power.h` for shutdown-safe Forte command locking and uses generic mixer lifetime helpers from `mixer.h` and `helper.h`.

## Integration Points

`mixer_quirks.c` calls `snd_forte_controls_create()` for `0x1235:8010` and `snd_scarlett_controls_create()` for first-generation Scarlett 6i6, 8i6, 18i6, 18i8, and 18i20 IDs. The created ALSA controls integrate with the normal USB mixer cache/resume path through `usb_mixer_elem_info.head.resume` callbacks. Newer Scarlett generations are intentionally dispatched to other modules, not this file.

## Risks

The protocol and many layouts are reverse-engineered, and some model comments mark configurations as untested. Dynamic enum offsets must match hardware routing indexes; off-by-one errors can expose misleading route names or send invalid source IDs. Forte readback is cache/default based, so initial UI state can differ from hardware until a value is written. The sample-rate initialization is hardcoded to 48 kHz for Scarlett creation. Matrix control creation can add many controls, so allocation or registration failures must unwind through generic mixer lifetime handling.

## Test/Build Signals

Build signals include successful compilation with UAC2 constants and exported prototypes from `mixer_scarlett.h`. Runtime validation should check `amixer` enumeration for each supported USB ID, correct route labels for dynamic enums, matrix gain get/put behavior, mute inversion, Forte input-control writes with cached resume replay, clock sync reads, and absence of controls when `mixer->protocol` indicates UAC1.
