# Research: sources/linux/sound/usb/mixer_maps.c

## Purpose

`mixer_maps.c` supplies static device-specific mixer mapping tables for the USB audio mixer implementation. It exists for devices whose descriptors produce ambiguous names, misleading names, broken controls, incorrect dB ranges, selector labels that need human-readable names, or connector notifications that need delegation. The file is included directly by `mixer.c`, making its structs and static arrays local to that translation unit.

## Important APIs/Data Structures

- `struct usbmix_dB_map`: replacement dB range with `min`, `max`, and optional `min_mute` flag.
- `struct usbmix_name_map`: per-unit mapping with unit `id`, optional replacement `name`, optional `control` selector, and optional dB override. Entries with no name and no dB override are interpreted by `mixer.c` as disabled controls.
- `struct usbmix_selector_map`: per-selector-unit item labels with selector unit `id`, item `count`, and an array of item names.
- `struct usbmix_ctl_map`: top-level lookup entry keyed by USB ID or BADD subclass id. It points to a name map, selector map, and optional connector delegation map.
- Device maps such as `extigy_map`, `mp3plus_map`, `audigy2nx_map`, `maya44_map`, `justlink_map`, `aureon_51_2_map`, motherboard codec maps, headset maps, and Bose/Sennheiser/Microsoft dB correction maps.
- Selector maps such as `c400_selectors` and `audigy2nx_selectors`.
- Connector maps such as `asus_zenith_ii_connector_map`, `trx40_mobo_connector_map`, and `gigabyte_b450_connector_map`.
- `usbmix_ctl_maps`: primary USB vendor/product lookup table used for ordinary descriptor-driven devices.
- `uac3_badd_usbmix_ctl_maps`: BADD profile subclass lookup table used when `mixer.c` synthesizes controls for UAC3 BADD devices.

## Control Flow

This file has no functions; control flow is data-driven through `mixer.c`. During ordinary mixer creation, `snd_usb_mixer_controls()` scans `usbmix_ctl_maps` for `chip->usb_id`. A matching entry sets `state.map`, `state.selector_map`, and `mixer->connector_map`.

When feature, mixer, selector, processing, extension, input terminal, or connector controls are built, `mixer.c` calls `find_map()` with the active `usbmix_name_map`. Matching entries can provide the ALSA control name, target a specific control selector on a unit, override dB reporting, or suppress the control entirely when the entry lacks both name and dB metadata.

Selector-unit parsing calls `check_mapped_selector_name()` against the selected `usbmix_selector_map` before deriving item names from terminal descriptors. Connector notification handling calls `delegate_notify()` against `mixer->connector_map` to remap device-originated status events to the unit/control/channel that owns the ALSA jack control.

For UAC3 BADD devices, `snd_usb_mixer_controls_badd()` uses `uac3_badd_usbmix_ctl_maps` keyed by BADD function subclass. Those maps provide user-facing control names for synthesized playback, capture, sidetone, and insertion controls because BADD devices do not carry the normal class-specific descriptors.

## Dependencies

`mixer_maps.c` depends on being included from `mixer.c` after `mixer.h` and USB audio headers are available. It uses `u32`, `u8`, `bool`, `USB_ID()`, UAC feature-unit constants, UAC3 BADD IDs/subclasses, and `struct usbmix_connector_map` from `mixer.h`.

The maps are tightly coupled to `mixer.c` semantics:

- `name == NULL` with no dB map means ignore/disable the matching control.
- `control == 0` means match any control selector for the unit, unless a more specific lookup is requested.
- `dB` overrides populate `usb_mixer_elem_info` dB fields and mark the range initialized.
- Connector maps are optional and only affect notification/control delegation for devices that assign them in `usbmix_ctl_maps`.

## Integration Points

- `snd_usb_mixer_controls()` uses `usbmix_ctl_maps` to customize ordinary USB audio devices by USB vendor/product ID.
- `snd_usb_mixer_controls_badd()` uses `uac3_badd_usbmix_ctl_maps` to name synthesized UAC3 BADD controls.
- `__build_feature_ctl()`, `build_mixer_unit_ctl()`, `build_audio_procunit()`, and `parse_audio_selector_unit()` consume name maps for naming, dB overrides, and suppression.
- `parse_audio_selector_unit()` consumes selector maps for enum item names.
- `build_connector_control()`, `snd_usb_mixer_notify_id()`, and UAC2/UAC3 interrupt handling consume connector maps for jack control naming and event delegation.
- The file documents some device topologies in comments, which serve as maintenance context for maps that would otherwise look arbitrary.

## Risks

- The file is data-only but behaviorally sensitive. A wrong unit id or control selector can hide valid controls, leave broken firmware controls exposed, assign misleading names, or apply an incorrect dB scale.
- Because maps are keyed by USB ID, hardware revisions sharing an ID but differing in topology may need conservative entries; a workaround for one firmware can regress another.
- Suppression is encoded implicitly as an entry with no name and no dB map. This is compact but easy to misread during maintenance.
- Selector maps must keep `count` aligned with the actual number of selector inputs. If the count is too small, fallback names are used; if it is too large for the provided names, consumers could read invalid entries.
- Connector delegation maps affect notifications as well as jack control status. Incorrect delegation can make controls stale or notify the wrong ALSA element.
- Direct inclusion into `mixer.c` means these static definitions are not separately compiled or type-checked as an independent module; ordering and available macro/type context are part of the contract.

## Test/Build Signals

Build signals include successful compilation of `mixer.c` after textual inclusion of this file, with all USB IDs, UAC constants, BADD IDs, and connector-map structures resolved.

Runtime validation should focus on devices listed in `usbmix_ctl_maps` and BADD subclasses listed in `uac3_badd_usbmix_ctl_maps`. Expected signals include clearer ALSA mixer names, absent controls for known-broken units, correct capture/playback/selector labels, sane dB ranges for mapped devices, and jack notifications delivered to the visible connector controls. Negative signals include missing expected controls, duplicate or confusing names, nonfunctional volume sliders, wrong selector choices, or stale jack state after hardware insertion/removal.
