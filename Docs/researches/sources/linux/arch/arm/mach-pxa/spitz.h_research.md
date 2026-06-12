# Research: sources/linux/arch/arm/mach-pxa/spitz.h

## Purpose
Collects Sharp Spitz-family board constants shared by the board-support and PM files.

## Important APIs/Data Structures
- Defines the board GPIO numbering for buttons, SD, USB, charger, CompactFlash, audio, and LCD-related signals.
- Defines keypad matrix geometry and strobe/sense bit positions.
- Includes forward declarations used by the board code, including references to platform devices and SharpSL charger structures.

## Control Flow
No executable flow lives here. The constants drive control flow in `spitz.c` and `spitz_pm.c`, where they are used for GPIO requests, IRQ mapping, and platform-data wiring.

## Dependencies
Includes local IRQ definitions and framebuffer types. It is tightly coupled to the legacy non-DT Spitz board support.

## Integration Points
Used by machine setup, charger management, and any local subsystem helper that needs stable board pin IDs.

## Risks
The header is effectively the board pinout contract. Any mismatch between these IDs and hardware reality breaks multiple peripherals at once.

## Test/Build Signals
Validated indirectly by successful compilation of Spitz board files and correct runtime behavior of the devices keyed off these GPIO values.
