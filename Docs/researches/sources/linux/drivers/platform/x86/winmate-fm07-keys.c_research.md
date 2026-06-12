# Research: sources/linux/drivers/platform/x86/winmate-fm07-keys.c

## Purpose
Implements a polled input driver for five front-panel keys on Winmate FM07/FM07P systems.

## Important APIs/Data Structures
Uses fixed EC I/O ports `PORT_CMD` and `PORT_DATA`, EC command/address constants, key range `KEY_F13` through `KEY_F17`, an input polling callback `fm07keys_poll()`, a platform driver/device pair, and a DMI table matching Winmate IP30 systems.

## Control Flow
Module init first checks DMI, registers the platform driver, then creates a simple platform device. Probe allocates an input device, claims the two I/O port regions, sets key capabilities, configures polling at 20 ms, and registers the input device. The polling function flushes pending EC output, sends a read command for the key register, waits for data readiness with loop timeouts, reports active-low key states, and syncs input.

## Dependencies
Depends on DMI, platform device APIs, input polling support, legacy x86 port I/O, and exclusive I/O port region reservation.

## Integration Points
Integrates with the Linux input subsystem as host-bus function keys. It is self-instantiated after DMI validation rather than relying on firmware-enumerated devices.

## Risks
Busy-wait polling over fixed I/O ports is hardware-specific and could conflict if DMI matching is too broad. Timeout paths only rate-limit warnings and skip a poll. Key mapping is generic F13-F17, so userspace policy must assign meaning.

## Test/Build Signals
Build with input polling and platform driver support. Runtime signals include successful DMI match, reserved I/O regions, an input device named "Winmate FM07 front-panel keys", and `evtest` events for F13-F17 without timeout warnings.
