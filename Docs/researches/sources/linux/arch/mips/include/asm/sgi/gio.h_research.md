# Research: sources/linux/arch/mips/include/asm/sgi/gio.h

## Purpose
This header documents the SGI GIO bus address map and the encoding of GIO device IDs. It provides constants for identifying slot windows and decoding board identity values returned by GIO devices.

## Important APIs/Data Structures
Important macros include `GIO_ID(x)`, `GIO_32BIT_ID`, `GIO_REV(x)`, `GIO_64BIT_IFACE`, `GIO_ROM_PRESENT`, `GIO_VENDOR_CODE(x)`, and the base-address constants `GIO_SLOT_GFX_BASE`, `GIO_SLOT_EXP0_BASE`, and `GIO_SLOT_EXP1_BASE`.

## Control Flow
The file is declarative. Driver or platform code reads a device ID from a slot, uses the macros to extract product ID, revision, bus width, ROM presence, and vendor code, and maps device MMIO based on the slot base constants.

## Dependencies
The header is self-contained and has no includes.

## Integration Points
GIO bus enumeration, platform probing, and SGI graphics/expansion-device drivers depend on these address and ID definitions to interpret what is present in each slot.

## Risks
The main risk is assuming all IDs are 32-bit wide. The comments explicitly note that IDs below 128 are effectively 8-bit and leave upper bits undefined. Code that ignores that nuance could misidentify devices.

## Test/Build Signals
Build signals are minimal because the file only exports macros. Runtime signals would include correct slot probing and reliable decoding of installed GIO devices on supported SGI systems.
