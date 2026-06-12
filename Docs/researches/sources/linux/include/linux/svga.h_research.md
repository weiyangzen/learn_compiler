# Research: sources/linux/include/linux/svga.h

## Purpose
This header provides helper structures and APIs for legacy SVGA framebuffer drivers, covering VGA register programming, framebuffer format matching, tiled text operations, PLL calculation, and timing setup.

## Important APIs/Data Structures
Important structures are `struct vga_regset`, `struct svga_fb_format`, `struct svga_timing_regs`, and `struct svga_pll`. Inline helpers include `svga_wattr()`, `svga_wseq_mask()`, `svga_wcrt_mask()`, and `svga_primary_device()`. External helpers include register programming functions, tile operations, capability reporting, PLL computation, timing validation/programming, and format matching.

## Control Flow
Drivers describe register bit ranges and timing registers, then call multi-register writers to program values into VGA sequencer and CRT registers. Format matching maps `fb_var_screeninfo` requests to fixed framebuffer layout. Timing functions validate requested mode parameters and program horizontal and vertical values with supplied scaling factors. Tile helpers implement fbcon tiled text operations.

## Dependencies
The header depends on `linux/pci.h` and `video/vga.h`, and relies on framebuffer types such as `fb_info`, `fb_var_screeninfo`, and `fb_fix_screeninfo` provided by included video headers.

## Integration Points
It integrates with framebuffer SVGA drivers and PCI device probing. `svga_primary_device()` checks the PCI command I/O bit to identify primary VGA devices.

## Risks
Register programming is hardware-specific and uses raw I/O memory operations. Incorrect bit ranges or timing values can produce invalid display modes. The terminator macros for register and format arrays must be present to avoid overrun in helper implementations.

## Test/Build Signals
Build signals include framebuffer driver compilation against this header. Runtime signals include mode validation success, visible framebuffer output, correct text tile operations, and absence of invalid register writes during mode set.
