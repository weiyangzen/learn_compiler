# Research: sources/linux/arch/m68k/68000/screen.h

## Purpose
Carries a built-in monochrome LCD bitmap and dimensions for 68x328 LCD initialization paths.

## Important APIs/Data Structures
Defines `screen_width`, `screen_height`, and static bitmap array `screen_bits[]`, all wrapped by `#ifdef CONFIG_INIT_LCD`.

## Control Flow
There is no executable logic. The file contributes data that can be compiled into the image when LCD initialization support is enabled.

## Dependencies
Depends on `CONFIG_INIT_LCD`. It is generated-style asset data rather than handwritten logic.

## Integration Points
Related boot code in `head.S` and the 68x328 board setup path can use built-in display assets during very early boot. It complements `bootlogo.h` and `bootlogo-vz.h` by providing another raw screen asset in the same family directory.

## Risks
Because the bitmap is a large embedded static array, size growth directly affects kernel image size. The lack of metadata beyond width/height means any consumer must already know the expected pixel format and layout.

## Test/Build Signals
Only compiled when LCD init is enabled. Validation is visual: the early LCD path must render correctly and not corrupt memory when the array is consumed.
