# Research: sources/linux/include/uapi/linux/serio.h

## Purpose
`serio.h` defines the userspace-visible constants for serio input ports, including port types, protocol IDs, error flags, and the ioctl used to set port type.

## Important APIs/Data Structures
`SPIOCSTYPE` is the ioctl for setting a serio port type. Error/status flags include timeout, parity, frame, and out-of-band data. Port type constants identify XT, i8042, RS232, HIL, passthrough, and related controllers. Protocol constants identify devices such as serial mice, Sun keyboards, SpaceBall/SpaceOrb, touchscreens, Wacom, CEC adapters, and other serio-attached devices.

## Control Flow
There is no internal flow. Serio drivers and userspace diagnostics use the constants to classify input ports and attached protocols. An ioctl can request a port type change where supported.

## Dependencies
The header depends on Linux constant and ioctl definitions.

## Integration Points
Integration points include input serio core, PS/2 and i8042 drivers, serial input drivers, udev/hwdb-style classification, and low-level input diagnostics.

## Risks
Protocol numbers are ABI-visible and must remain stable. Misclassification can bind the wrong input driver or misinterpret byte streams. Error flags must be preserved so higher layers can distinguish data from timeout/parity/frame conditions.

## Test/Build Signals
Signals include input driver builds, serio device enumeration tests, protocol binding tests, ioctl validation, and error-flag propagation checks.

