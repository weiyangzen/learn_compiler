# Research: sources/linux/drivers/input/mouse/byd.c

## Purpose
`byd.c` implements support for BYD PS/2 touchpads as a `psmouse` protocol subdriver. It detects BYD devices, sends a BYD-specific initialization sequence, decodes four-byte packets, and reports an absolute-position touchpad to the input subsystem.

## Important APIs/Data Structures
- Public entry points are `byd_detect()` and `byd_init()`, declared in `byd.h`.
- `struct byd_data` stores timer state, parent `psmouse`, absolute coordinates, last-touch timestamp, button state, and active-touch state.
- `byd_process_byte()` is installed as the `psmouse` packet handler.
- `byd_reset_touchpad()` sends the Intellimouse and BYD configuration command sequence.
- Packet and command constants describe PS/2 flag bits, pad dimensions, timeout, BYD config commands, and packet Z-byte meanings.

## Control Flow
Detection sends repeated `SETRES` commands and `GETINFO`, then checks the response signature. Initialization resets and configures the touchpad, allocates private state, installs disconnect/reconnect/protocol callbacks, sets packet size to four bytes, disables resync, and configures the input device for absolute X/Y, touch, finger tool, and left/right buttons. Packet handling validates the standard PS/2 always-one bit, waits for a full packet, distinguishes absolute start packets from relative motion packets, updates absolute coordinates, reports touch and buttons, and arms a timer to clear touch after inactivity.

## Dependencies
The driver depends on the PS/2 mouse core, `ps2_command()`, `psmouse_reset()`, timers, serio receive pausing, jiffies timing, and input ABS/key APIs. It is built into `psmouse.o` with `CONFIG_MOUSE_PS2_BYD`.

## Integration Points
`psmouse-base` calls `byd_detect()` and `byd_init()` through the PS/2 protocol selection path. The input subsystem sees a pointer-class absolute touchpad with no relative axes. `byd.h` is the small public interface for the rest of the PS/2 mouse code.

## Risks
The driver reconstructs absolute position from a mix of absolute start packets and relative deltas, so packet loss or sign-extension mistakes can drift coordinates. The inactivity timer changes touch state asynchronously and must pause serio RX while reporting. The initialization sequence contains many magic BYD commands; unsupported firmware may reject commands or behave differently.

## Test/Build Signals
Build signal is successful `psmouse` compilation with `CONFIG_MOUSE_PS2_BYD`. Runtime signals include BYD signature detection, successful reset/init sequence, four-byte packet handling without bad-data warnings, correct `ABS_X`/`ABS_Y` ranges and resolution, touch release after timeout, and reconnect success after reset.
