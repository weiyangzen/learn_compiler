# Research: sources/linux/include/video/maxinefb.h

## Purpose
`maxinefb.h` defines address and register constants for the DECstation 5000/xx onboard framebuffer and IMS332 video controller.

## Important APIs/Data Structures
The header defines `MAXINEFB_IMS332_ADDRESS` for the controller register base, `DS5000_xx_ONBOARD_FBMEM_START` for framebuffer memory, and IMS332 register numbers for cursor RAM, color palette, and cursor color palette. The comments document the default 1024x768x8 framebuffer and the palette encoding as `0x00BBGGRR`.

## Control Flow
A framebuffer driver maps or directly accesses the KSEG1 physical addresses, multiplies IMS332 register numbers by four to obtain byte offsets, initializes palette/cursor state, and writes framebuffer memory at the defined base.

## Dependencies
The header includes `<asm/addrspace.h>` for `KSEG1ADDR()`, tying it to MIPS address-space definitions. It has no include guard in the shown file, so duplicate inclusion relies on compiler tolerance for repeated macro definitions.

## Integration Points
It integrates with DECstation platform framebuffer probing, palette setup, cursor setup, and direct framebuffer memory access. The constants are platform-specific rather than a reusable display API.

## Risks
The register constants are register numbers, not byte offsets; forgetting the multiply-by-four rule causes incorrect IO. The fixed KSEG1 addresses are only meaningful on the intended MIPS hardware. Palette byte order is hardware-specific and can easily be confused with RGB ordering.

## Test/Build Signals
Build signals are successful compilation on the DECstation/MIPS configuration with `KSEG1ADDR()` available. Runtime signals are visible framebuffer memory at the expected address, working 256-entry palette updates, and correct hardware cursor RAM/color programming.
