# Research: sources/linux/arch/x86/include/uapi/asm/boot.h

## Purpose
Exposes legacy boot-time VGA mode selector constants for x86 boot protocol consumers.

## Important APIs/Data Structures
The API is the trio `NORMAL_VGA`, `EXTENDED_VGA`, and `ASK_VGA`.

## Control Flow
There is no code path. Bootloaders or setup utilities pass one of these values in boot parameters to influence early console/video mode selection.

## Dependencies
Standalone UAPI boot protocol header.

## Integration Points
Part of the x86 boot ABI used before the full kernel console stack is available.

## Risks
Low risk and mostly compatibility-related; wrong constants would cause incorrect early video mode negotiation with bootloaders.

## Test/Build Signals
Build signal is header installation. Runtime signal is correct early VGA mode selection when legacy boot paths are used.
