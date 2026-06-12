# Research: sources/linux/sound/usb/mixer.h

## Purpose

`mixer.h` declares the shared USB audio mixer state, mixer element metadata, value type constants, helper macros, and public entry points used by the USB audio mixer implementation and related quirk code. It is the contract between the mixer core in `mixer.c`, other USB audio driver components, and mixer quirk modules.

## Important APIs/Data Structures

- `struct usbmix_connector_map`: maps a notification/source unit id to another delegated id, with optional replacement control and channel fields. `mixer.c` uses this for devices whose connector events need to be associated with a different ALSA control.
- `struct usb_mixer_interface`: per-control-interface mixer object. It stores the owning `snd_usb_audio`, current host interface, list linkage, control-error policy, interrupt URBs, `id_elems` lookup table, UAC protocol version, connector map, remote-control state, disconnect state, and quirk private callbacks/data.
- `MAX_CHANNELS`: cap of 64 logical mixer channels used for channel masks and cache arrays.
- Mixer value type enum: `USB_MIXER_BOOLEAN`, `USB_MIXER_INV_BOOLEAN`, signed/unsigned 8/16/32-bit value formats, and `USB_MIXER_BESPOKEN` for non-standard controls.
- `struct usb_mixer_elem_list`: base node stored per ALSA control, including parent mixer, per-unit linked-list pointer, optional `snd_kcontrol`, unit id, standard-info flag, and dump/resume callbacks.
- `for_each_mixer_elem(list, mixer, id)`: iterates all mixer elements registered under one unit id in `mixer->id_elems`.
- `mixer_elem_list_to_info(list)`: converts the base list node to `struct usb_mixer_elem_info`.
- `struct usb_mixer_elem_info`: standard mixer control payload with control selector, channel mask, index offset, read-only masks, channel count, value type, raw min/max/resolution, exposed max, dB range, cache bitmap/values, initialization flag, min-mute flag, and optional private data.

Public functions include mixer creation/destruction, notification, ALSA control registration, standard element initialization, TLV reporting, suspend/resume, and current-value get/set helpers:

- `snd_usb_create_mixer()`
- `snd_usb_mixer_disconnect()`
- `snd_usb_mixer_notify_id()`
- `snd_usb_mixer_set_ctl_value()`
- `snd_usb_mixer_add_list()`
- `snd_usb_mixer_add_control()`
- `snd_usb_mixer_elem_init_std()`
- `snd_usb_mixer_vol_tlv()`
- `snd_usb_mixer_suspend()`
- `snd_usb_mixer_resume()`
- `snd_usb_set_cur_mix_value()`
- `snd_usb_get_cur_mix_value()`
- `snd_usb_mixer_elem_free()`
- `snd_usb_feature_unit_ctl`

## Control Flow

The header does not implement runtime behavior, but it defines the data flow used by `mixer.c`. A `usb_mixer_interface` owns an `id_elems` array indexed by USB audio unit id. Each ALSA control created by parser code embeds or references a `usb_mixer_elem_list`; standard controls use `usb_mixer_elem_info` and are linked into the relevant per-unit list through `snd_usb_mixer_add_list()`.

Notifications and resume paths use the same indexing model. `snd_usb_mixer_notify_id()` receives a unit id, iterates elements with `for_each_mixer_elem()`, clears cached values in `usb_mixer_elem_info`, and notifies ALSA. Resume walks registered element lists and invokes their per-element resume callbacks, normally restoring cached values through the get/set helpers.

Value conversion and transport are split between metadata in `usb_mixer_elem_info` and the public helper functions. The ALSA control callbacks use `min`, `max`, `res`, `max_exposed`, `val_type`, channel masks, and cache fields to translate ALSA-visible values into USB class requests and back.

## Dependencies

The header includes `<sound/info.h>` for `struct snd_info_buffer` and callback declarations, while relying on other included headers in translation units for types such as `struct snd_usb_audio`, `struct usb_host_interface`, `struct snd_kcontrol`, list heads, URBs, wait queues, and integer aliases.

It depends on ALSA control concepts (`snd_kcontrol`, TLV callback shape, control element registration) and USB audio driver state (`snd_usb_audio`). It also forward-declares `struct media_mixer_ctl` for remote/media mixer integration without requiring the full media header here.

## Integration Points

- `mixer.c` implements all declared functions and consumes every structure defined here.
- USB audio probe/remove/power-management paths call `snd_usb_create_mixer()`, `snd_usb_mixer_disconnect()`, `snd_usb_mixer_suspend()`, and `snd_usb_mixer_resume()`.
- Quirk code can use `snd_usb_feature_unit_ctl`, `snd_usb_mixer_set_ctl_value()`, `snd_usb_mixer_add_control()`, and the element structures to build or adjust controls.
- Interrupt/status handling uses `id_elems` plus `for_each_mixer_elem()` to translate device-originated unit notifications into ALSA control notifications.
- Proc/debug dumping uses `usb_mixer_elem_dump_func_t` callbacks attached to each element.

## Risks

- The `id_elems` contract assumes unit ids fit the implementation-side `MAX_ID_ELEMS` table. Any caller linking an element with an out-of-range id would corrupt memory; parser code must enforce descriptor validity before initialization.
- `cache_val` and `cached` are sized around `MAX_CHANNELS` and use bit operations keyed by logical channels. Off-by-one channel handling between master channel `0` and numbered channels is a recurring correctness risk.
- `private_free`, `private_suspend`, `private_data`, and element-level `private_data` allow quirk extensions; ownership must be clear to avoid leaks or double frees on disconnect/error paths.
- `USB_MIXER_BESPOKEN` bypasses standard restore behavior, so non-standard controls need their own lifecycle handling.
- Read-only masks distinguish master and per-channel writability. Incorrect masks can expose controls as writable even though writes are later suppressed or rejected.

## Test/Build Signals

Build signals include successful inclusion from `mixer.c` and quirk modules without incomplete-type misuse, plus consistent prototypes for all implemented functions.

Runtime signals include successful mixer allocation with a populated `id_elems` table, controls correctly linked under their unit IDs, notification delivery through `for_each_mixer_elem()`, value cache restoration on resume, and clean disconnect/free behavior. Header-contract regressions usually surface as compile errors, missing symbols, broken quirk builds, cache/notification failures, or crashes during mixer teardown.
