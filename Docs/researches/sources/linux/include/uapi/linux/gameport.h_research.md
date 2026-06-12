# Research: sources/linux/include/uapi/linux/gameport.h

## Purpose
This header defines legacy gameport mode and vendor identifier constants for joystick/gameport input support.

## Important APIs/Data Structures
Exports include mode constants `GAMEPORT_MODE_DISABLED`, `GAMEPORT_MODE_RAW`, and `GAMEPORT_MODE_COOKED`, plus vendor IDs for Analog, Mad Catz, Logitech, Creative, Genius, InterAct, Microsoft, Thrustmaster, Gravis, and Guillemot. There are no structs or ioctls.

## Control Flow
The header has no executable flow. Drivers and userspace-facing input/gameport code use the constants to label or configure gameport operation modes and vendor-specific devices.

## Dependencies
The header is standalone.

## Integration Points
It integrates with the Linux input subsystem's legacy gameport layer and older joystick drivers.

## Risks
The interface is legacy and sparse. Vendor IDs are ABI labels; changing them would break consumers that compare numeric values.

## Test/Build Signals
Signals include input/gameport driver compilation and any legacy joystick utility builds that include the header.
