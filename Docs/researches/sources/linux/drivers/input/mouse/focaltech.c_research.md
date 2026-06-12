# Research: sources/linux/drivers/input/mouse/focaltech.c

## Purpose

`focaltech.c` implements support for FocalTech PS/2 touchpads identified by firmware PNP IDs. It detects devices safely even when full support is not enabled, switches supported hardware into its native 6-byte packet protocol, decodes touch/absolute/relative packets, and reports multitouch buttonpad events through the input subsystem.

## Important APIs/Data Structures

- `focaltech_detect()` matches `FLT0101`, `FLT0102`, and `FLT0103` via `psmouse_matches_pnp_id()`.
- `focaltech_init()` allocates private state, reads size, switches protocol, configures input capabilities, and installs psmouse callbacks.
- Packet type constants: `FOC_TOUCH`, `FOC_ABS`, `FOC_REL`; maximum slots: `FOC_MAX_FINGERS`.
- `struct focaltech_finger_state` tracks active/valid state and absolute coordinates per finger.
- `struct focaltech_hw_state` stores the finger array, contact width, and clickpad pressed state.
- `struct focaltech_data` stores max coordinates and current hardware state.

## Control Flow

Detection is PNP-only and does not issue disruptive hardware commands. Full initialization resets the device, reads touchpad size from a private register, sends repeated `0x10f8`/scale/enable commands to enter the native protocol, clears relative mouse defaults, sets absolute multitouch capabilities, and disables generic rate/resolution/scale changes. Runtime byte handling waits for six bytes, dispatches by the low nibble of byte 0, updates stored finger state, and then reports all valid active slots with `input_mt_report_slot_state()`, pointer emulation, `BTN_LEFT`, and `input_sync()`. Reconnect resets and re-runs the protocol switch; disconnect resets and frees private state.

## Dependencies

This file depends on libps2 commands, psmouse core state/callbacks, serio firmware IDs, Linux input multitouch helpers, and slab allocation. It includes `psmouse.h` and `focaltech.h`.

## Integration Points

`psmouse-base.c` calls `focaltech_detect()` early because the device can be confused by later probes. When configured, `focaltech_init()` is installed as the protocol initializer for `PSMOUSE_FOCALTECH`; otherwise detection still helps the core restrict probing and fall back to safer bare PS/2 behavior. Input events are emitted on the primary `psmouse->dev`.

## Risks

The native protocol is only partially understood, and comments explicitly note limited validation and unsupported resync/rate/resolution/scale operations. Invalid or missing absolute packets leave fingers active but not valid until coordinates arrive. Relative packet finger indices can underflow before comparison, so packet corruption mostly logs errors and may skip updates. Device size computation is acknowledged as uncertain.

## Test/Build Signals

Build depends on `CONFIG_MOUSE_PS2_FOCALTECH` for the full driver body. Runtime logs report invalid finger indices, unknown packet types, size-read failures, and protocol-switch failures. Validation should cover PNP detection, fallback behavior when full support is absent, 5-slot multitouch reporting, clickpad press reporting, coordinate clamping, reconnect, and absence of generic psmouse rate/resolution side effects.
