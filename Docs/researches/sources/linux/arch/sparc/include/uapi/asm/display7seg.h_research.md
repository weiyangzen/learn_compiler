# Research: sources/linux/arch/sparc/include/uapi/asm/display7seg.h

## Purpose
Defines the userspace API for the CP1400/CP1500 seven-segment display driver.

## Important APIs/Data Structures
- Ioctls `D7SIOCRD`, `D7SIOCWR`, and `D7SIOCTM` expose read/write/translate-mode control.
- Flag bits `D7S_POINT`, `D7S_ALARM`, and `D7S_FLIP` control decimal point, alarm LED, and display inversion.
- Character codes `D7S_0`..`D7S_BLANK` enumerate supported numerals, letters, segment groups, and blanking.

## Control Flow
Userspace encodes a display state value using the flag bits plus a low five-bit glyph code, then sends it through ioctl operations to the device driver.

## Dependencies
Uses standard ioctl encoding conventions.

## Integration Points
Consumed by the platform-specific display driver and any service tooling that manipulates front-panel indicators on supported Sun systems.

## Risks
ABI numbers and display encoding are fixed once exported. The semantic dependence on display orientation (`D7S_FLIP`) means userland must understand hardware state to avoid misleading front-panel output.

## Test/Build Signals
Build signal is exported-header compilation. Runtime validation is successful ioctl interaction with the display device.
