# Research: sources/linux/drivers/video/fbdev/cyber2000fb.h

## Purpose
This header defines the CyberPro register map, bitfields, chip identifiers, and limited external interface used by the CyberPro framebuffer driver and companion modules.

## Important APIs/Data Structures
The header declares `struct cyberpro_info`, forward-declares `struct cfb_info`, and declares `cyber2000fb_enable_extregs()` and `cyber2000fb_disable_extregs()`. It defines MMIO sizing constants, palette size, RAMDAC control bits, extended VGA registers, video/capture/TV registers, bus-master registers, graphics co-processor registers, pixel formats, command bits, and chip ID constants.

## Control Flow
There is no runtime control flow beyond the optional `debug_printf()` helper. The macros are consumed by the C driver when enabling MMIO, programming modes, controlling RAMDAC power, configuring optional I2C/DDC, and issuing blitter commands.

## Dependencies
The debug helper depends on `DEBUG`, `CONFIG_DEBUG_LL`, varargs support, and an external `printascii()` on supported low-level debug builds. The public declarations depend on kernel device and I2C structures being visible where the header is included.

## Integration Points
`cyber2000fb.c` includes this header for all register constants. External CyberPro-specific modules can use `struct cyberpro_info` and the extreg enable/disable functions while treating `struct cfb_info` as opaque.

## Risks
The header exposes many raw offsets and bit definitions without type safety. Comments warn that writing Cyber20x0 registers from interrupt context is unsafe. Consumers must coordinate access to extended register windows or they can corrupt mode-setting, DDC, or capture state.

## Test/Build Signals
Build signals are successful compilation of `cyber2000fb.c` and any companion CyberPro modules against these definitions. Runtime signals are indirect: correct register programming for mode setup, acceleration, capture-related users, and optional DDC/I2C access.
