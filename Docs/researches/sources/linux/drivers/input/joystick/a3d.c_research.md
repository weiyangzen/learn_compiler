# Research: sources/linux/drivers/input/joystick/a3d.c

## Purpose

`a3d.c` is a gameport protocol driver for FP-Gaming Assassin 3D and MadCatz Panther-family controllers. It decodes the digital A3D packet protocol, reports relative mouse-like and joystick events, and can expose an auxiliary cooked analog gameport for non-Panther-XL modes.

## Important APIs/Data Structures

- `struct a3d` stores the parent gameport, optional child ADC gameport, input device, cached axes/buttons, mode, packet length, counters, and physical path.
- `a3d_read_packet()` performs timing-sensitive raw gameport reads and captures 3-bit symbols.
- `a3d_csum()` validates packet checksums.
- `a3d_read()` decodes packets into input events or cached analog state based on mode.
- `a3d_poll()` is the parent gameport poll handler.
- `a3d_drv` is a `gameport_driver` registered with `module_gameport_driver()`.

## Control Flow

The gameport core calls `a3d_connect()` for available ports. Probe allocates state and an input device, opens the gameport in raw mode, reads an identification packet, validates checksum and mode, installs a 20 ms poll handler, and configures input capabilities. Panther XL devices expose absolute joystick axes, hats, buttons, and relative mouse axes directly. Other modes expose relative mouse events through the input device and create a child gameport whose cooked reads return cached axes/buttons.

When the input device or child ADC gameport is opened, polling starts on the parent gameport. Each poll reads a packet, verifies length/mode/checksum, increments bad counters on failure, and reports decoded events with `input_sync()`. Disconnect unregisters the input device, unregisters any child gameport, closes the parent gameport, clears driver data, and frees state.

## Dependencies

The driver depends on the generic gameport bus, input core, raw gameport timing helpers, polling timers in `gameport.c`, and input ABS/REL/KEY reporting APIs.

## Integration Points

It binds as a gameport protocol driver to host ports from providers such as NS558 or PCI gameport drivers. It registers an input device consumed by evdev/joydev and, for some modes, registers a child gameport for analog-style consumers.

## Risks

Packet reading disables local interrupts and depends on calibrated gameport timing, so slow or noisy hardware can cause bad packets. Mode parsing supports only known ids and rejects unknown devices. Child gameport lifetime must stay nested under the parent to avoid stale `port_data`. Direct bit assignments to capability arrays require correct bit positions.

## Test/Build Signals

Build signals include `CONFIG_JOYSTICK_A3D` and `CONFIG_GAMEPORT`. Runtime signals include successful raw open, recognized mode name, periodic polling, input events for relative motion/buttons or Panther XL axes/hats, optional child gameport registration, and clean disconnect without active polling.
