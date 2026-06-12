# Research: sources/linux/drivers/mfd/cgbc-core.c

## Purpose
Implements the Congatec Board Controller core driver for selected x86 modules. It creates a DMI-gated platform device, manages the controller session/command protocol over I/O ports, exposes firmware version sysfs, and registers watchdog, GPIO, I2C, hwmon, and backlight children.

## Important APIs/Data Structures
- `cgbc_command()` is exported for child drivers to send command packets and receive data/status with checksum validation.
- `cgbc_session_request()` and `cgbc_session_release()` acquire/release a board-controller session handle.
- `cgbc_devs[]` registers `cgbc-wdt`, `cgbc-gpio`, two `cgbc-i2c` instances, `cgbc-hwmon`, and `cgbc-backlight`.
- `cgbc_resources[]` maps fixed I/O port windows for session and command spaces.
- `cgbc_version_show()` exposes `cgbc_version`.

## Control Flow
Module init checks a DMI table for supported Congatec boards, registers a simple platform device with fixed I/O resources, then registers the platform driver. Probe maps the two I/O windows, initializes the mutex, requests a session, reads firmware revision via `cgbc_command()`, and registers children. Commands lock the session, wait for strobe readiness, write command bytes plus XOR checksum, trigger execution, read status/data/checksum, and release access.

## Dependencies
Depends on DMI matching, platform devices, I/O port mapping, polling helpers, MFD core, sysfs attributes, mutexes, and CGBC public structures.

## Integration Points
Child drivers call `cgbc_command()` against the shared `cgbc_device_data`. The two I2C children are distinguished by MFD cell IDs.

## Risks
Fixed I/O ports and DMI gating assume only known boards expose this controller. Protocol checksum, command-index mode changes, and session handling are fragile. Remove releases the session before removing children, so child teardown must not issue commands after that point.

## Test/Build Signals
Build with CGBC core and child drivers. Runtime checks include DMI match/no-match behavior, session acquisition, valid `cgbc_version`, child creation, command success/error/status paths, and checksum failure handling.
