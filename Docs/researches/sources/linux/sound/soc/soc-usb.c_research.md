# Research: sources/linux/sound/soc/soc-usb.c

## Purpose
`soc-usb.c` implements the ASoC side of USB audio offload coordination. It maintains a global list of registered USB offload backend ports, matches USB bus devices to ASoC backend components through device-tree phandles or device nodes, exposes route/status helper APIs, and forwards USB connect/disconnect notifications to backend callbacks.

## Important APIs/Data Structures
- `usb_ctx_list` stores registered `struct snd_soc_usb` contexts and is protected by `ctx_mutex`.
- `snd_soc_usb_allocate_port()` allocates and initializes a backend port context with component and private data.
- `snd_soc_usb_add_port()`, `snd_soc_usb_remove_port()`, and `snd_soc_usb_free_port()` manage global port registration and lifetime.
- `snd_soc_usb_setup_offload_jack()` creates a `USB Offload Jack` and binds it to a component.
- `snd_soc_usb_update_offload_route()` calls the backend route callback to report selected card/PCM/path information for kcontrols.
- `snd_soc_usb_find_priv_data()` returns backend private data for a matching USB device.
- `snd_soc_usb_find_supported_format()` checks whether USB audio has a substream matching requested PCM params.
- `snd_soc_usb_connect()` and `snd_soc_usb_disconnect()` notify the matching backend context of USB device arrival or removal.

## Control Flow
Device matching first tries to parse the USB device's `usb-soc-be` phandle and match it against registered backend component device nodes. If no phandle is present, it falls back to matching the USB device node directly. All list lookup and callback dispatch paths take `ctx_mutex`.

A backend allocates a port context, fills optional callbacks in `struct snd_soc_usb`, and calls `snd_soc_usb_add_port()`. Adding the port inserts it into the global list and asks USB audio to rediscover devices. Removing or freeing a port deletes it from the list under the same mutex.

USB audio code calls connect or disconnect helpers with a bus device and `struct snd_soc_usb_device`. If a matching ASoC context exists and has `connection_status_cb`, the callback is invoked with a boolean connected state. Route and private-data helpers use the same lookup path. Format support delegates to USB audio's supported-substream lookup and returns `-EOPNOTSUPP` when no matching substream exists.

## Dependencies
- Device tree phandle APIs for `usb-soc-be` matching.
- Linux USB and ALSA USB audio internals through `../usb/card.h`.
- ASoC component, card jack, and jack binding helpers.
- ALSA PCM hw_params for format matching.

## Integration Points
- ASoC USB offload backend components register `struct snd_soc_usb` contexts with this file.
- USB audio discovery calls into this file for connect/disconnect and supported-format checks.
- Machine or component controls can use `snd_soc_usb_update_offload_route()` to expose selected USB card/PCM routing.
- User space observes offload availability through the USB offload jack created by `snd_soc_usb_setup_offload_jack()`.

## Risks
- The global context list is protected by a mutex, but callbacks are invoked while the mutex is held; backend callbacks must avoid reentrant list operations or long blocking paths.
- Matching depends on correct device-tree topology or direct node equality; bad phandles lead to silent no-context behavior in several helpers.
- `snd_soc_usb_connect()` and disconnect return success when no context exists, so callers must not treat zero as proof that an offload backend handled the event.
- Port lifetime must ensure callbacks are not racing with removal and private data remains valid.
- `snd_soc_usb_find_supported_format()` depends on USB audio's current card/substream registry.

## Test/Build Signals
- Build coverage should include ASoC USB offload users and ALSA USB audio support.
- Runtime signals include successful creation of `USB Offload Jack`, rediscovery after adding a port, route callback updates, and connection callbacks on USB plug/unplug.
- Negative tests should cover missing `usbdev`, missing phandle, no matching context, unsupported PCM params, and repeated add/remove/free of ports.
