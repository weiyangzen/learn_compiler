# Research: sources/linux/drivers/input/mouse/elantech.c

## Purpose

`elantech.c` implements the Elantech PS/2 touchpad protocol and its optional SMBus handoff path. It detects Elantech hardware with PS/2 "magic knock" sequences, queries firmware/capability/range data, switches devices into absolute mode, decodes hardware-version-specific packets, exposes debug/register sysfs controls, and optionally instantiates an `elan_i2c` SMBus companion for newer devices.

## Important APIs/Data Structures

- Detection/init exports: `elantech_detect()`, `elantech_init_ps2()`, `elantech_init_smbus()`, and `elantech_init()` are consumed by the psmouse protocol table.
- Command helpers: `synaptics_send_cmd()`, `elantech_send_cmd()`, `elantech_ps2_command()`, `elantech_read_reg*()`, and `elantech_write_reg*()` encode the device-specific PS/2 command sequences.
- Packet handlers: `elantech_process_byte()` dispatches to v1-v4 packet check/report functions once `psmouse->pktsize` bytes are accumulated.
- `struct elantech_device_info` carries firmware, capabilities, coordinate ranges, resolution, bus, quirks, and command function selection.
- `struct elantech_data` stores live register shadows, parity table, v4 finger positions, optional TrackPoint input device, and copied device info.
- Sysfs attributes are built with `PSMOUSE_DEFINE_ATTR` and grouped in `elantech_attr_group`.

## Control Flow

Detection resets/disables the PS/2 device, sends scale commands, validates the Elantech signature, then queries firmware version and rejects likely false positives. Initialization resets again, calls `elantech_query_info()` to derive hardware version, ranges, SMBus capability, trackpoint presence, DMI quirks, CRC mode, and buttonpad/middle-button status. `elantech_init()` prefers SMBus when host-notify support is usable and otherwise falls back to `elantech_setup_ps2()`.

The PS/2 setup path allocates `struct elantech_data`, builds the parity table, writes absolute-mode registers, configures input event capabilities, creates sysfs attributes, optionally registers a second relative TrackPoint `input_dev`, and installs `psmouse` callbacks. Runtime packet flow is `ps2_interrupt()` in the core into `elantech_process_byte()`, then version-specific validation and reporting: v1/v2 report single/semi-multitouch data, v3 combines head/tail packets for two fingers and can pass TrackPoint packets, and v4 handles status/head/motion packets with up to five multitouch slots. Reconnect resets the device, verifies detection, applies a DMI re-enable workaround, and restores absolute mode.

## Dependencies

This file depends on Linux input, multitouch, DMI, I2C/property APIs, libps2, serio, unaligned access helpers, `psmouse.h`, `elantech.h`, and `elan_i2c.h`. It calls `psmouse_smbus_init()` and `psmouse_smbus_cleanup()` when SMBus support is configured. It also depends on psmouse core helpers for standard button reporting, sysfs attribute plumbing, reset/deactivate behavior, and logging.

## Integration Points

`psmouse-base.c` registers this driver in the psmouse protocol table as `PSMOUSE_ELANTECH` and `PSMOUSE_ELANTECH_SMBUS`. The PS/2 path reports directly through the primary psmouse `input_dev`; the optional trackpoint path reports through a second `input_dev`. The SMBus path creates an `i2c_board_info` for `elan_i2c` with software-node properties derived from PS/2 queries, leaving the PS/2 side as a companion/breadcrumb when needed.

## Risks

The code is highly quirk-driven: DMI tables, firmware version checks, CRC signature changes, and model-specific register sequences decide whether hardware works or falls back to bare PS/2. Packet validation mistakes can produce lost sync or cursor jumps. Register writes are command-sequence-sensitive and retried with sleeps, so suspend/resume and reconnect behavior are fragile. The SMBus path creates software fwnodes but this file does not explicitly free the fwnode in the visible path, making ownership assumptions important. TrackPoint report-id conversion and v4 coordinate deltas are additional high-risk device-specific paths.

## Test/Build Signals

Build coverage depends on `CONFIG_MOUSE_PS2_ELANTECH`, `CONFIG_MOUSE_PS2_ELANTECH_SMBUS`, `CONFIG_MOUSE_ELAN_I2C_SMBUS`, `CONFIG_DMI`, and I2C/input multitouch support. Runtime signals include psmouse info/warn/error logs for firmware assumptions, capability query results, SMBus setup attempts, failed register reads/writes, packet dumps when debug is enabled, and sysfs attribute creation failures. Practical validation requires PS/2 Elantech hardware across v1-v4, host-notify SMBus devices, suspend/resume reconnect, multitouch slot reporting, clickpad/middle-button behavior, and TrackPoint coexistence.
