# Research: sources/linux/drivers/input/joystick/iforce/iforce-main.c

## Purpose
This is the shared I-Force input-device initialization and force-feedback control layer. It identifies devices, configures input capabilities, creates the FF device, and provides callbacks for playback, upload, erase, gain, and autocenter.

## Important APIs/data structures
`iforce_device[]` maps vendor/product IDs to names, button maps, ABS maps, and FF capabilities. `iforce_init_device()` is exported for transport drivers. Internal callbacks include `iforce_playback()`, `iforce_set_gain()`, `iforce_set_autocenter()`, `iforce_upload_effect()`, and `iforce_erase_effect()`.

## Control flow
Transport drivers allocate `struct iforce`, set `xport_ops`, and call `iforce_init_device()`. Initialization allocates an input device, initializes locks/waitqueues/device memory, queries device ID packets, selects a known device type, sets key/axis/FF bits and ranges, creates the FF device if effects are supported, and registers input. Open starts transport I/O and enables FF; close disables FF, waits for transmit completion, and stops I/O.

## Dependencies
The file depends on the shared iforce header, input and FF APIs, resource management, unaligned little-endian helpers, and transport callbacks for query/send/start/stop operations.

## Integration points
USB and serio transports call `iforce_init_device()` with `BUS_USB` or `BUS_RS232`. The input FF core calls back into this file, which delegates concrete effect packet construction to `iforce-ff.c` and sending to `iforce-packets.c`.

## Risks
The device table includes duplicate vendor/product pairs with different names, so the first match wins. Upload serialization uses the `FF_CORE_UPDATE` flag and depends on status packets to clear it; missing status responses can leave effects temporarily un-updatable. Close warns if userspace still owns effects.

## Test/build signals
Build requires the common iforce object and exported symbols. Runtime tests should verify ID query timeout behavior, known and unknown device naming, FF effect count limiting to `IFORCE_EFFECTS_MAX`, gain/autocenter commands, and clean input unregister through both transports.
