# Research: sources/linux/drivers/input/mouse/touchkit_ps2.c

## Purpose

This file provides psmouse protocol support for eGalax TouchKit PS/2 touchscreens. It detects the controller with a vendor command, configures the input device as an absolute touchscreen, and decodes 5-byte packets into X/Y/touch events.

## Important APIs/Data Structures

- `touchkit_ps2_detect()` is the public probe/init entry point used by psmouse.
- `touchkit_ps2_process_byte()` is installed as `psmouse->protocol_handler` after detection.
- Macros define the packet coordinate range (`TOUCHKIT_MAX_XC`, `TOUCHKIT_MAX_YC`), command encoding (`TOUCHKIT_SEND_PARMS()`), and packet field extraction (`TOUCHKIT_GET_TOUCHED()`, `TOUCHKIT_GET_X()`, `TOUCHKIT_GET_Y()`).

## Control Flow

- Detection sends a one-byte active command through `ps2_command()` using the TouchKit command format.
- The controller must echo `TOUCHKIT_CMD`, length/status `0x01`, and `TOUCHKIT_CMD_ACTIVE`; otherwise probing returns `-ENODEV`.
- When `set_properties` is true, the driver replaces mouse capabilities with `EV_KEY | EV_ABS`, configures `BTN_TOUCH`, sets ABS_X/ABS_Y ranges, names the device, sets packet size to 5, and installs the packet handler.
- The packet handler waits until exactly five bytes are present, reports ABS_X, ABS_Y, BTN_TOUCH, syncs the input device, and returns `PSMOUSE_FULL_PACKET`.

## Dependencies

- Depends on psmouse/libps2 for command dispatch and packet callbacks.
- Uses Linux input core helpers for absolute axis and touch reporting.
- The public prototype is provided by `touchkit_ps2.h`.

## Integration Points

- Integrated into the psmouse protocol selection flow through `touchkit_ps2_detect()`.
- Exposes a touchscreen-like input device rather than a relative mouse after `set_properties`.
- Uses `psmouse->vendor`, `psmouse->name`, `psmouse->pktsize`, and `psmouse->protocol_handler` as its handoff contract to the psmouse core.

## Risks

- The driver assumes fixed 5-byte packet framing with no extra validation beyond `pktcnt`; noisy streams may produce wrong coordinates until psmouse resynchronizes.
- Detection depends on a specific command response, so firmware variants with different active responses will not bind.
- The code clears mouse key bits and sets only touch capability; any device with additional buttons would not be represented.

## Test/Build Signals

- Build signal: successful compilation with psmouse and libps2 symbols.
- Probe signal: `touchkit_ps2_detect()` returns 0 and the input device is named `eGalax Touchscreen`.
- Runtime signal: every 5-byte packet produces ABS_X/ABS_Y within `0..0x07ff` and BTN_TOUCH state changes.
