# Research: sources/linux/drivers/input/mouse/maplemouse.c

## Purpose

`maplemouse.c` is the SEGA Dreamcast Maple bus mouse driver. It registers a Maple function driver for mouse devices, polls device condition data while the input device is open, and translates Maple mouse reports into Linux input events.

## Important APIs/Data Structures

- `struct dc_mouse` stores the input device and Maple device pointer.
- `dc_mouse_callback()` decodes Maple response bytes into buttons, X/Y relative motion, and wheel movement.
- `dc_mouse_open()` and `dc_mouse_close()` start and stop periodic `maple_getcond_callback()` polling.
- `probe_maple_mouse()` allocates/registers the input device and attaches driver data.
- `remove_maple_mouse()` unregisters input and clears Maple callbacks.
- `dc_mouse_driver` registers for `MAPLE_FUNC_MOUSE`.

## Control Flow

Probe allocates driver state and an input device, sets EV_KEY/EV_REL capabilities, assigns open/close callbacks, registers the input device, and stores `dc_mouse` as Maple driver data. On open, Maple polling is requested at `HZ/50`; the callback reads the receive buffer, inverts button bits, subtracts 512 from relative axes, reports left/middle/right buttons plus X/Y/wheel deltas, and syncs. Close disables polling by scheduling the callback with interval zero. Remove nulls the Maple callback, unregisters input, clears driver data, and frees state.

## Dependencies

The file depends on Dreamcast Maple bus APIs, input core, module/init infrastructure, slab allocation, timers/HZ, and kernel byte access. It is platform-specific to systems with Maple bus support.

## Integration Points

The Maple bus matches devices by `MAPLE_FUNC_MOUSE` and invokes the driver's probe/remove callbacks through `maple_driver_register()`. The input device is parented implicitly through Maple device conversion in open/close using `to_maple_dev(&dev->dev)`.

## Risks

The callback casts byte offsets to `unsigned short *`, which relies on alignment/endian behavior of the platform. Button mapping uses bit masks that should be checked against Maple protocol expectations; `BTN_MIDDLE` uses `buttons & 9`, which reports true for either bit 0 or bit 3 and may be intentional or suspicious. Probe sets `mdev->driver` manually after registration, so Maple core expectations matter. Polling lifecycle depends on open/close being balanced.

## Test/Build Signals

Build requires Maple bus support. Runtime validation needs Dreamcast mouse hardware or Maple emulation, open/close polling behavior, correct relative motion/wheel signs, button mapping, and clean removal with no callbacks after device unregister.
