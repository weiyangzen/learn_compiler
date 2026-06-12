# Research: sources/linux/drivers/gpu/drm/drm_mipi_dsi.c

## Purpose

This file implements the DRM MIPI DSI bus core and common helpers for MIPI DSI peripherals. It registers the `mipi-dsi` bus type, creates DSI child devices from explicit descriptors or Device Tree nodes, tracks registered DSI hosts, binds MIPI DSI drivers, and provides convenience APIs for generic DSI packets, MIPI DCS commands, Display Stream Compression commands, and multi-command error aggregation.

## Important APIs/Data Structures

- `mipi_dsi_bus_type` defines bus matching, uevent modalias creation, and generic PM callbacks for DSI devices.
- `struct mipi_dsi_device`, `struct mipi_dsi_host`, `struct mipi_dsi_host_ops`, `struct mipi_dsi_driver`, `struct mipi_dsi_msg`, and `struct mipi_dsi_packet` are the central bus, transfer, and protocol objects.
- Device lifecycle APIs include `mipi_dsi_device_register_full()`, `devm_mipi_dsi_device_register_full()`, `mipi_dsi_device_unregister()`, `mipi_dsi_host_register()`, and `mipi_dsi_host_unregister()`.
- Attachment APIs include `mipi_dsi_attach()`, `mipi_dsi_detach()`, and `devm_mipi_dsi_attach()`, which delegate to host `attach` and `detach` callbacks.
- Protocol helpers include `mipi_dsi_create_packet()`, `mipi_dsi_generic_write()`, `mipi_dsi_generic_read()`, `mipi_dsi_dcs_write()`, `mipi_dsi_dcs_read()`, DSC helpers, DCS power/display/brightness/geometry helpers, and their `_multi()` variants.
- `struct mipi_dsi_multi_context` carries `dsi` and `accum_err` so panel init sequences can stop at the first failed transfer.

## Control Flow

- Bus matching first tries OF driver matching and then falls back to comparing the DSI device name against the driver name. Uevents use OF modaliases when possible, otherwise they emit a `mipi-dsi:` modalias based on the device name.
- Device registration validates the descriptor pointer and virtual channel, allocates a `mipi_dsi_device`, assigns the firmware node, channel, and type string, then calls `device_add()`. The release path drops the OF node and frees the device allocation.
- Host registration scans available OF children with a `reg` property and creates DSI devices for them before adding the host to the global `host_list` under `host_lock`. Host unregistration detaches and unregisters child devices, then removes the host from the list.
- `mipi_dsi_attach()` and `mipi_dsi_detach()` are thin stateful wrappers around host operations. Attach marks `dsi->attached` only after the host callback succeeds; detach refuses unattached devices and clears the attached flag before calling the host detach callback.
- All command helpers eventually build a `mipi_dsi_msg` and call `mipi_dsi_device_transfer()`, which verifies that the host has a transfer callback, adds low-power mode flags when `MIPI_DSI_MODE_LPM` is set, and delegates to `host->ops->transfer`.
- Packet creation validates packet type and channel, fills the four-byte header, encodes short-packet parameters or long-packet word count, and points long packets at the caller-owned payload.
- Driver registration wraps `probe`, `remove`, and `shutdown` callbacks with bus-level adapters before calling `driver_register()`. The bus itself is registered with a `postcore_initcall`.

## Dependencies

- Linux driver core APIs provide `struct bus_type`, `device_initialize()`, `device_add()`, `device_unregister()`, driver registration, PM callbacks, module aliases, and managed cleanup actions.
- Device Tree support supplies OF modalias matching, child-node enumeration, `reg` parsing, firmware-node assignment, and host lookup by OF node.
- DRM headers provide DSI definitions, DSC PPS structures, DRM logging, and media bus format mapping.
- MIPI command constants come from `<video/mipi_display.h>`, while pixel bus format constants come from `<linux/media-bus-format.h>`.

## Integration Points

- DSI host drivers register a `struct mipi_dsi_host` and implement host ops. Panel, bridge, and peripheral drivers register as `struct mipi_dsi_driver` users of the `mipi-dsi` bus.
- Device Tree display graphs can create child DSI devices through `mipi_dsi_host_register()` and can resolve hosts through `of_find_mipi_dsi_host_by_node()`.
- Panel drivers use the DCS and generic helpers for initialization sequences, display on/off, sleep transitions, tearing-effect control, DSC configuration, address window setup, and brightness control.
- Bridge atomic bus-format negotiation can use `drm_mipi_dsi_get_input_bus_fmt()` to map DSI pixel formats to `MEDIA_BUS_FMT_*` input formats.
- Managed APIs integrate with normal Linux device teardown by registering cleanup actions with `devm_add_action_or_reset()`.

## Risks

- The command helpers do not serialize transfers themselves; callers and host drivers must enforce any panel, bridge, or hardware sequencing rules.
- `mipi_dsi_device_register_full()` frees the device directly on `device_add()` failure after `device_initialize()`, so changes to this path need care to preserve driver-core lifetime expectations.
- Host registration ignores errors from OF child-device creation, so malformed or deferred child nodes may not fail host registration directly.
- Many simple DCS helpers are marked deprecated in favor of `_multi()` wrappers, but still remain exported; callers can miss accumulated-error handling if they use the older functions in long sequences.
- Brightness byte order differs between the legacy and "large" helpers, so replacing one with the other can alter panel behavior.
- `mipi_dsi_detach()` clears `attached` before invoking the host detach callback, so a failing detach leaves software state already marked detached.

## Test/Build Signals

- Build coverage is visible through many exported symbols and the `postcore_initcall(mipi_dsi_bus_init)` bus registration path.
- Runtime registration can be observed through successful binding of `mipi-dsi` devices, OF modalias matching, and child devices named from the parent host and virtual channel.
- Command-path smoke tests should exercise hosts with and without `transfer`, `attach`, and `detach` callbacks to verify `-ENOSYS`, `-EINVAL`, and success paths.
- Packet helper tests should cover short packets, long packets, invalid data types, channels above 3, and zero-length DCS writes.
- Panel bring-up logs from `_multi()` helpers are useful failure signals because they record the command class and first accumulated transfer error.
