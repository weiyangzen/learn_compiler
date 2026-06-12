# Research: sources/linux/drivers/input/mouse/synaptics.c

## Purpose

This file implements native Synaptics PS/2 touchpad support, including device detection, hardware query decoding, absolute/relative packet parsing, input-event reporting, pass-through serio support for tracksticks, DMI/PNP quirks, and optional SMBus InterTouch handoff into the RMI4 stack.

## Important APIs/Data Structures

- Public entry points declared in `synaptics.h`: `synaptics_detect()`, `synaptics_reset()`, `synaptics_module_init()`, `synaptics_init_absolute()`, `synaptics_init_relative()`, `synaptics_init_smbus()`, and `synaptics_init()`.
- `struct synaptics_device_info` carries queried identity, model, firmware, board, capability, extended capability, resolution, and min/max coordinate data.
- `struct synaptics_data` is the per-device runtime state attached to `psmouse->private`; it stores current mode, packet type, pass-through port state, AGM state, forcepad state, and the queried device info.
- Packet helpers such as `synaptics_parse_hw_state()`, `synaptics_process_packet()`, `synaptics_report_mt_data()`, and `synaptics_process_byte()` translate 6-byte Synaptics packets into input core events.
- Mode/query helpers such as `synaptics_mode_cmd()`, `synaptics_send_cmd()`, `synaptics_query_hardware()`, and `synaptics_set_mode()` encode the special PS/2 sliced-command protocol.

## Control Flow

- Detection uses repeated `PSMOUSE_CMD_SETRES` followed by `PSMOUSE_CMD_GETINFO`; byte 1 must be `0x47` before the device is accepted as Synaptics.
- Initialization resets the PS/2 device, queries identity/model/firmware/capabilities/resolution, applies coordinate quirks, allocates `struct synaptics_data`, sets the hardware mode, configures input capabilities, and installs psmouse callbacks.
- In absolute PS/2 mode, each completed 6-byte packet enters `synaptics_process_byte()`, is validated against old/new absolute masks, optionally routed to a pass-through port, then decoded and reported as buttons, ABS axes, pressure, finger width, and semi-MT/MT events.
- In relative mode, the driver leaves packet handling to the generic `psmouse_process_byte()` and exposes a `disable_gesture` sysfs attribute when supported.
- `synaptics_init()` prefers SMBus InterTouch when the touchpad advertises `SYN_CAP_INTERTOUCH()` and policy permits it; otherwise it falls back to native PS/2 setup.

## Dependencies

- Depends on the psmouse/libps2 stack for PS/2 commands, packet dispatch, reconnect, rate control, and serio integration.
- Uses Linux input and input-mt helpers for key, ABS, REL, semi-MT, slot assignment, and pointer emulation reporting.
- Uses DMI and psmouse PNP matching for hardware quirks such as Toshiba KBC rate limiting, OLPC relative-mode fallback, Cr-48 MT reporting, ForcePad detection, and SMBus allow lists.
- Optional InterTouch paths depend on `CONFIG_MOUSE_PS2_SYNAPTICS_SMBUS`, `CONFIG_RMI4_SMB`, I2C board info, and `psmouse_smbus_init()`.

## Integration Points

- Called by the broader psmouse protocol selection code through the exported detection/init functions in `synaptics.h`.
- Registers an optional child `SERIO_PS_PSTHRU` port so trackstick or external mouse bytes can be delivered through the parent touchpad.
- Hands newer devices to an SMBus `rmi4_smbus` companion with `struct rmi_device_platform_data` populated from Synaptics capabilities and PNP quirks.
- Exposes per-device sysfs through the psmouse attribute mechanism for relative-mode gesture disabling.

## Risks

- Packet validation has relaxed and strict modes because firmware does not behave uniformly; overly strict changes could reject real hardware, while overly loose changes could desynchronize packet streams.
- Coordinate quirks are keyed by PNP ID, board ID, and firmware behavior; changing query or quirk order can alter userspace-visible axis ranges.
- ForcePad and clickpad handling repurpose button bits, so regressions can break primary click or multi-finger gesture reporting.
- Pass-through routing uses parent and child serio state; races or wrong packet identification can send bytes to the wrong device.
- SMBus handoff is policy-heavy and configuration-dependent; breadcrumb cleanup matters when the RMI4 companion cannot be created.

## Test/Build Signals

- Build signals come from successful compilation under `CONFIG_MOUSE_PS2_SYNAPTICS` and, separately, `CONFIG_MOUSE_PS2_SYNAPTICS_SMBUS`.
- Runtime probe logs include touchpad model, firmware, capabilities, board ID, firmware ID, queried coordinate ranges, and SMBus handoff attempts.
- Functional signals include ABS_X/ABS_Y/ABS_PRESSURE events, BTN_TOUCH ordering before ABS reporting, MT slot output for image/advanced gesture sensors, pass-through trackstick behavior, and successful suspend/reconnect.
- Failure signals include `Unable to query device`, `Unable to initialize device`, packet `PSMOUSE_BAD_DATA`, and hardware mismatch messages on reconnect.
