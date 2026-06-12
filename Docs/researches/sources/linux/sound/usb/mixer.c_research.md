# Research: sources/linux/sound/usb/mixer.c

## Purpose

`mixer.c` implements the standard ALSA mixer-control path for USB Audio Class devices. It parses AudioControl descriptors for UAC1, UAC2, and UAC3, creates ALSA `snd_kcontrol` instances for feature, mixer, selector, processing, extension, clock-validity, and connector/jack-detect controls, and translates ALSA get/put operations into class-specific USB control transfers. It also handles UAC3 BADD devices, mixer interrupt/status URBs, cached value invalidation, procfs diagnostics, disconnect, suspend, and resume.

The file directly includes `mixer_maps.c`, so static per-device mapping data is compiled into this implementation and used during descriptor parsing to rename, suppress, or override controls.

## Important APIs/Data Structures

- `struct usb_audio_term`: local representation of a terminal or virtual unit with id, terminal type, channel count/config, and string descriptor index.
- `struct mixer_build`: parser state containing the current chip, mixer, raw class-specific descriptor buffer, visited-unit bitmaps, current output terminal, and optional name/selector maps.
- `snd_usb_create_mixer(chip, ctrlif)`: public constructor that allocates `struct usb_mixer_interface`, detects protocol, builds controls, creates interrupt handling, applies creation quirks, registers the mixer as an ALSA device, and links it to `chip->mixer_list`.
- `snd_usb_mixer_disconnect(mixer)`, `snd_usb_mixer_suspend(mixer)`, `snd_usb_mixer_resume(mixer)`: public lifecycle hooks for stopping URBs, quirk private data, cached value restore, and reactivation.
- `snd_usb_get_cur_mix_value()` / `snd_usb_set_cur_mix_value()`: exported helpers that read/write current mixer values, preserve the per-channel cache, and respect read-only masks.
- `snd_usb_mixer_set_ctl_value()`: lower-level setter used by local code and quirks, translating UAC1 `UAC_SET_CUR` or UAC2/UAC3 `UAC2_CS_CUR` requests into USB control messages.
- `snd_usb_mixer_add_list()` / `snd_usb_mixer_add_control()`: register ALSA controls and link mixer elements into `mixer->id_elems[unitid]` for notification, resume, and proc dumping.
- `snd_usb_mixer_elem_init_std()`: standard element initializer that assigns mixer/unit identity plus default dump and resume handlers.
- `const struct snd_kcontrol_new *snd_usb_feature_unit_ctl`: exported pointer for quirk code that wants to instantiate standard feature-unit controls.

Key local callback templates are `usb_feature_unit_ctl`, `usb_feature_unit_ctl_ro`, `usb_bool_master_control_ctl_ro`, `usb_connector_ctl_ro`, `mixer_procunit_ctl`, and `mixer_selectunit_ctl`. They connect ALSA info/get/put paths to USB class request helpers and value conversion routines.

## Control Flow

Mixer creation starts in `snd_usb_create_mixer()`. It allocates the mixer object and `id_elems` table, binds the control interface altsetting, derives `mixer->protocol` from the interface descriptor, and then chooses either `snd_usb_mixer_controls_badd()` for UAC3 BADD profiles or `snd_usb_mixer_controls()` for descriptor-driven devices. It then creates an optional interrupt URB, applies creation quirks, registers the ALSA codec device, creates the `usbmixer` proc entry on the first mixer, and links the mixer into the chip list.

For ordinary UAC devices, `snd_usb_mixer_controls()` initializes `mixer_build`, selects a per-USB-ID map from `usbmix_ctl_maps`, and walks class-specific output terminal descriptors. For each output terminal it records `state.oterm`, marks the terminal as visited, and recursively calls `parse_audio_unit()` on the output source. UAC2/UAC3 additionally parse clock sources/selectors and create output connector controls when the descriptor exposes readable connector/insertion status.

`parse_audio_unit()` guards against duplicate visits via `unitbitmap`, locates and validates the descriptor, and dispatches by `(protocol, descriptor subtype)`. Feature units call `parse_audio_feature_unit()`, mixer units call `parse_audio_mixer_unit()`, selector units call `parse_audio_selector_unit()`, clock sources call `parse_clock_source_unit()`, and processing/extension units share `build_audio_procunit()`. Effect units are recognized but intentionally skipped.

Feature control construction is centered on `__build_feature_ctl()`. It resolves static mapping entries, skips ignored controls, allocates `usb_mixer_elem_info`, derives value type and channel/read-only masks, creates a writable or read-only `snd_kcontrol`, chooses the ALSA control name from maps, descriptor strings, terminal names, output direction, and control type, obtains min/max/resolution with `get_min_max_with_quirks()`, attaches TLV dB callbacks for volumes, applies quirk hooks, checks suspicious volume ranges, and registers the control.

Mixer-unit controls reuse the feature get/put callbacks but interpret `cval->control` as the input-channel selector. Selector units allocate an enum item list from mapped selector names, input terminal names, or fallback `Input N` labels. Processing and extension units use static tables to expose supported processing fields as integer or boolean controls.

ALSA get/put callbacks read current device state through `get_ctl_value()` and write through `snd_usb_mixer_set_ctl_value()`. UAC1 reads simple byte/word values; UAC2/UAC3 use `CUR` or `RANGE` request formats with size derived from `val_type`. Values are converted between raw signed USB representations and ALSA zero-based ranges by `convert_signed_value()`, `convert_bytes_value()`, `get_relative_value()`, and `get_abs_value()`.

Status notification uses `snd_usb_mixer_status_create()` to submit an interrupt URB if the control interface exposes an interrupt IN endpoint. `snd_usb_mixer_interrupt()` parses UAC1 status words or UAC2-style interrupt messages, delegates connector IDs when needed, invalidates caches, and calls `snd_ctl_notify()`. `snd_usb_mixer_notify_id()` provides the same invalidation/notification behavior for callers that already know a unit id.

Suspend kills mixer and remote-control URBs. Resume walks every registered mixer element, calls its resume handler to restore cached values or refresh connector state, applies resume quirks, and resubmits the interrupt URB.

## Dependencies

This file depends on Linux USB and USB Audio descriptor definitions from `<linux/usb/audio*.h>`, ALSA core/control/info/TLV APIs, and local headers `usbaudio.h`, `mixer.h`, `helper.h`, `mixer_quirks.h`, and `power.h`. It calls descriptor helpers such as `snd_usb_find_desc()`, `snd_usb_find_csint_desc()`, `snd_usb_validate_audio_desc()`, `uac_*` accessor macros, and USB I/O helpers such as `snd_usb_ctl_msg()`.

It depends on `mixer_maps.c` by textual inclusion for `struct usbmix_*` definitions, `usbmix_ctl_maps`, and `uac3_badd_usbmix_ctl_maps`. It calls quirk hooks including `snd_usb_mixer_fu_apply_quirk()`, `snd_usb_mixer_apply_create_quirk()`, `snd_usb_mixer_resume_quirk()`, and remote-control memory handling `snd_usb_mixer_rc_memory_change()`.

Power/runtime synchronization is handled around USB control messages with `CLASS(snd_usb_lock, pm)(chip)`, returning errors before bus I/O when the device is not usable.

## Integration Points

- ALSA control core: creates controls with `snd_ctl_new1()`, registers them with `snd_ctl_add()`, reports changes with `snd_ctl_notify()`, and removes them during mixer teardown.
- USB core: sends class-specific control transfers, receives interrupt endpoint status events, and manages URB allocation/submission/kill.
- USB audio device model: `struct snd_usb_audio` supplies card, USB device, quirk flags, USB ID, BADD profile, and mixer list linkage.
- Static mixer maps: USB-ID-specific names, disabled controls, selector labels, dB overrides, and connector delegation maps alter parsing and notification behavior.
- Quirk subsystem: external quirk code can create extra controls, alter feature-unit controls, supply private data/free/suspend callbacks, and adjust resume behavior.
- Proc diagnostics: the first mixer creates a `usbmixer` proc entry that dumps mixer units, controls, value ranges, dB ranges, and type information.

## Risks

- Descriptor parsing is highly dependent on device firmware correctness; malformed lengths, invalid source chains, loops, oversized channel counts, and matrix bitmap overflows must be contained to avoid bogus controls or memory overrun.
- `MAX_ID_ELEMS` and `MAX_CHANNELS` bound unit IDs and logical channels. Devices outside these assumptions are skipped or may not be fully represented.
- UAC2/UAC3 RANGE parsing only reads the first triplet and SET for RANGE/MEM is not implemented. Interrupt handling also leaves RANGE/MEM updates as TODOs.
- Volume probing writes test values to devices to detect sticky controls and actual resolution, then restores the saved value. Devices with fragile firmware may still react poorly despite safeguards.
- Static maps can disable or rename controls by USB ID. Incorrect map entries can hide useful controls, expose broken ones, or misroute connector notifications.
- Cache invalidation relies on unit/control/channel notification matching. Delegated connector maps and multi-control units are especially sensitive to correct IDs.
- UAC3 BADD control creation is inferred from endpoint packet sizes and predefined profile assumptions because class-specific descriptors are absent; unusual BADD devices may fail validation.

## Test/Build Signals

Build signals are kernel compilation of this translation unit with the surrounding USB audio driver and successful resolution of descriptor helper macros, ALSA control APIs, quirk hooks, and the included `mixer_maps.c` definitions.

Runtime signals include successful `snd_usb_create_mixer()` during USB audio probe, expected controls appearing in ALSA mixer applications, readable TLV dB data for volume controls, proc output under `usbmixer`, and correct behavior across suspend/resume and disconnect.

Behavioral validation should exercise representative UAC1, UAC2, UAC3, mapped-quirk, connector-jack, selector, processing/extension, and UAC3 BADD devices. Important negative signals are kernel logs reporting invalid descriptors, skipped invalid volumes, suspicious dB ranges, failed control reads/writes, sticky mixer disabling, failed interrupt URB creation, or controls that do not update after device notifications.
