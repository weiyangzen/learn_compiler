# Research: sources/linux/drivers/tty/serdev/Kconfig

## Purpose
Defines configuration switches for the serial device bus (`serdev`) and its common tty-port controller backend.

## Important APIs/Data Structures
The primary symbol is `SERIAL_DEV_BUS`, a tristate menuconfig enabling core support for devices attached over serial ports. Nested symbol `SERIAL_DEV_CTRL_TTYPORT` enables tty-port based serdev controllers.

## Control Flow
When `SERIAL_DEV_BUS` is enabled, the Kconfig menu exposes `SERIAL_DEV_CTRL_TTYPORT`. The tty-port controller is a boolean that depends on `TTY` and on `SERIAL_DEV_BUS != m`, with default `y`.

## Dependencies
Depends directly on `TTY` for the tty-port controller. The `SERIAL_DEV_BUS != m` constraint prevents a built-in tty-port controller from depending on a modular serdev core in an invalid way.

## Integration Points
These symbols drive compilation in the local Makefile: `CONFIG_SERIAL_DEV_BUS` builds the core bus object, and `CONFIG_SERIAL_DEV_CTRL_TTYPORT` builds the tty-port bridge.

## Risks
The default `y` for the controller under `SERIAL_DEV_BUS` can change build coverage for serial drivers that register serdev controllers. Misconfigured tristate relationships would break link ordering or leave serial-attached devices undiscoverable.

## Test/Build Signals
Build matrix should cover serdev disabled, serdev built-in with tty-port controller, and serdev modular where the controller is unavailable by dependency. Kconfig validation should confirm no unmet direct dependencies.
