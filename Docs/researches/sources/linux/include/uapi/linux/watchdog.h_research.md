# Research: sources/linux/include/uapi/linux/watchdog.h

## Purpose
Defines the generic Linux watchdog character-device ioctl ABI and common capability/status flags.

## Important APIs/data structures
Exports `struct watchdog_info`, `WDIOC_*` ioctl numbers, option flags `WDIOF_*`, and set-options values `WDIOS_*`.

## Control flow
User space opens a watchdog device, queries support/status/boot status, sets timeout or pretimeout, sends keepalive pings, optionally enables/disables the card, and may read time left.

## Dependencies
Includes `linux/ioctl.h` and `linux/types.h`.

## Integration points
Used by watchdog daemons, hardware watchdog drivers, virtual watchdog devices, and system management tooling.

## Risks
Incorrect keepalive or magic-close handling can cause unintended resets. Capability flags must accurately describe device behavior to user space.

## Test/build signals
Signals include ioctl compile tests, timeout set/get, keepalive operation, pretimeout behavior, bootstatus reporting, and controlled reset tests in safe environments.
