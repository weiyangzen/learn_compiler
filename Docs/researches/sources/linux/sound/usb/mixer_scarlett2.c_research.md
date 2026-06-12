# Research: sources/linux/sound/usb/mixer_scarlett2.c

## Purpose

`mixer_scarlett2.c` implements the ALSA USB mixer support for Focusrite Scarlett 2nd/3rd/4th generation, Clarett USB/Clarett+, and Vocaster devices using Focusrite's vendor-specific control protocol. It creates model-dependent ALSA controls for routing, mixer gains, line output volume/mute, input level/pad/air/phantom/gain/autogain/safe mode, direct monitoring, meters, S/PDIF mode, Bluetooth volume, DSP compressor/EQ controls, MSD/standalone mode, and firmware/version reporting.

The file also owns a vendor `hwdep` interface named `Focusrite Control` for reading settings/firmware flash segments, erasing/writing the upgrade firmware segment, rebooting the device, and reporting the protocol version. Newer devices can expose a base64 zlib JSON device-map through `/proc/asound/cardX/device-map.json.zz.b64`.

## Important APIs and Data Structures

- `int snd_scarlett2_init(struct usb_mixer_interface *mixer)` is the only exported entry point from this file. It checks UAC2 protocol, optionally delegates to `snd_fcp_init()`, matches the device table, honors `device_setup` disable/use-FCP flags, creates controls, registers hwdep, and registers the optional proc device-map entry.
- `struct scarlett2_device_entry` maps USB product IDs to a `struct scarlett2_device_info` and user-visible series name.
- `struct scarlett2_device_info` is the per-model capability record. It selects a config set, minimum firmware, optional device-map support, input-control counts, line-output labels/remapping, S/PDIF mode tables, port counts, mux assignment layouts for rate bands, and meter mapping.
- `struct scarlett2_config_set` and `struct scarlett2_config` describe device memory offsets, field sizes, activation command numbers, notification masks, parameter-buffer behavior, gain TLV scale, and autogain status text for each family.
- `struct scarlett2_data` is the runtime state attached to `mixer->private_data`. It contains USB synchronization (`usb_mutex`, `cmd_done`, sequence counter), state mutexes, delayed NVRAM-save work, interface/endpoint data, model-derived counts, firmware/flash metadata, update flags, cached control values, control pointers, mux state, mix matrix values, monitor-mix values, and hwdep flash-write state.
- `struct scarlett2_usb_packet` defines the vendor request/response frame: command, size, sequence, error, padding, and flexible payload.
- `struct scarlett2_notification` maps interrupt notification bits to local invalidation/update callbacks.
- `struct scarlett2_port`, `struct scarlett2_mux_entry`, and `struct scarlett2_meter_entry` encode the hardware port namespace and translation between device mux IDs, ALSA control ordering, and meter order.

## Control Flow

Initialization starts at `snd_scarlett2_init()`. The function ignores non-UAC2 mixers, optionally routes to the FCP driver if requested, finds the matching entry in `scarlett2_devices`, and exits early if disabled by `device_setup`. Otherwise it calls `snd_scarlett2_controls_create()`, then creates the hwdep and optional device-map proc file.

`snd_scarlett2_controls_create()` initializes private state, discovers the vendor-specific Focusrite Control interface, performs the proprietary USB initialization sequence, starts notification polling, reads firmware version, discovers flash segment numbers, creates firmware-version controls, reads device configuration, and creates ALSA controls. If MSD mode is enabled or firmware is too old, it creates only the limited controls needed to report firmware/MSD state. Otherwise it adds analogue output controls, analogue input controls, mux controls, mixer controls, meter controls, sync, direct monitor, speaker switching, talkback, standalone, power status, Bluetooth, and S/PDIF mode controls. It then enables full notification processing.

Vendor USB access is centralized in `scarlett2_usb()`. It builds a `scarlett2_usb_packet`, sends it over a class-specific OUT control transfer, waits for an ACK from the interrupt URB via `cmd_done`, then reads and validates the response over a class-specific IN control transfer. All requests are serialized by `private->usb_mutex`; direct get/set helpers layer on top of this function.

Configuration reads use `scarlett2_usb_get_config()`, which validates that the selected config item exists, reads byte/word/dword data or unpacks bit-sized fields, and converts little-endian values. Writes use `scarlett2_usb_set_config()` or `_buf()`, handling parameter-buffer writes for newer devices, bit modification for packed fields, activation commands, and delayed NVRAM save for older direct-write devices.

ALSA controls follow the same pattern: update helpers refresh cached state from the device; `*_ctl_get()` functions return cached values and refresh if a notification flag was set; `*_ctl_put()` functions validate state, update caches, write through the vendor protocol, and return ALSA change status. `scarlett2_add_new_ctl()` creates bespoke USB mixer controls and stores their private `usb_mixer_elem_info`.

Mux and mixer handling translate between ALSA-facing indexes and device-facing IDs. `scarlett2_usb_get_mux()` reads mux assignments and populates `private->mux`; `scarlett2_usb_set_mux()` emits all configured mux tables for each sample-rate band. `scarlett2_usb_get_mix()` and `scarlett2_usb_set_mix()` convert between ALSA dB-step indexes and raw mixer values via `scarlett2_mixer_values[]`.

Notifications are delivered through `scarlett2_notify()` from the interrupt URB. During early init only ACKs complete pending commands; once `running == 2`, each notification bit dispatches to callbacks that mark cached data stale and call `snd_ctl_notify()` for affected ALSA controls.

The hwdep path is stateful. Userspace selects a flash segment, optionally erases it, polls erase progress, reads a selected segment, writes only to the firmware upgrade segment after erase, and can reboot. The driver blocks device-accessing ALSA control paths during erase/firmware work by setting `hwdep_in_use`.

## Dependencies

This file depends on Linux USB APIs (`usb_device`, control transfers, interrupt URBs, descriptors), ALSA control APIs (`snd_kcontrol`, `snd_ctl_new1`, `snd_ctl_notify`, TLV metadata), ALSA hwdep APIs (`snd_hwdep_new`, hwdep file ops), ALSA proc/info APIs (`snd_card_proc_new`, `snd_info_entry_ops`), kernel memory/work/synchronization primitives, and userspace copy helpers.

Local includes provide the surrounding ALSA USB mixer structures and helper functions: `usbaudio.h`, `mixer.h`, `helper.h`, `mixer_scarlett2.h`, and `fcp.h`. The UAPI header `<uapi/sound/scarlett2.h>` supplies hwdep ioctl IDs, protocol version constants, flash segment IDs, and user-visible structures used by the firmware-update interface.

## Integration Points

- ALSA USB mixer initialization calls `snd_scarlett2_init()` through the declaration in `mixer_scarlett2.h`.
- The code attaches its private state to `usb_mixer_interface::private_data` and registers `private_free` and `private_suspend` callbacks for cleanup and pending config saves.
- Created ALSA controls integrate with normal mixer userspace through card, mixer, and PCM control interfaces.
- The interrupt URB owned by `mixer->urb` is reused for vendor notifications and must coexist with USB audio mixer lifetime management.
- `device_setup` bits select behavior: enable MSD mode support, disable this driver, or use the alternate FCP driver.
- The hwdep device gives firmware/configuration tools controlled access to flash operations.
- The optional proc file exposes the device-map blob for devices marked `has_devmap`.

## Risks

- The protocol is reverse engineered and heavily model-specific; incorrect offsets, activation command numbers, mux assignments, or meter maps can silently misroute audio or expose incorrect controls.
- Flash update handling is high risk. Segment selection intentionally avoids segment 0, writes are restricted to the firmware upgrade segment, and erase/write state is tracked, but regressions can still affect device firmware update behavior.
- The init sequence is described as cargo-cult proprietary behavior. Changes to sequencing, ACK handling, or timeouts can break communication on real hardware.
- Notification and control access state is subtle: stale flags, autogain locks, phantom switching, speaker switching, and `hwdep_in_use` all change control readability/writability.
- Several fixed-size arrays depend on model counts and compile-time maxima. Adding devices requires checking `SCARLETT2_*_MAX` bounds and mux/meter table sizes.
- Endianness and packed protocol structures are critical; incorrect size calculations or endian conversion will corrupt vendor requests.
- Delayed NVRAM saves and suspend cleanup require care so configuration changes are neither lost nor saved while the device is unavailable.

## Test/Build Signals

- Build signals include successful compilation against ALSA USB mixer, hwdep, proc/info, USB, and UAPI definitions; this file uses modern kernel helpers such as `__free(kfree)`, `guard(mutex)`, `struct_size()`, and `kzalloc_obj()`.
- Static review should check that each supported USB ID has a matching `scarlett2_device_info`, valid `config_set`, bounded port counts, terminated mux assignments, and terminated text arrays.
- Runtime smoke signals on supported hardware are: driver enabled log line, firmware version log, successful creation of firmware/min-firmware controls, no initialization error, expected ALSA mixer controls, notification-driven control updates, working meter reads, and correct behavior when MSD mode or too-old firmware causes reduced control creation.
- Firmware/hwdep validation should exercise protocol-version ioctl, segment selection, settings read, firmware segment erase/progress/write boundaries, and reboot behavior.
- Device-map validation on Gen 4/Vocaster devices should confirm that `/proc/asound/cardX/device-map.json.zz.b64` exists, has the reported size, and can be read across block boundaries.
