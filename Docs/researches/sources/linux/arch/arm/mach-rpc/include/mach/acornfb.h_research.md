# Research: sources/linux/arch/arm/mach-rpc/include/mach/acornfb.h

## Purpose
Provides Acorn-specific framebuffer helper logic for validating pixel-clock bandwidth and deriving VIDC20 PLL/FIFO settings.

## Important APIs/Data Structures
- `acornfb_bandwidth()` computes pixel bandwidth from `fb_var_screeninfo`.
- `acornfb_valid_pixrate()` checks the mode against VRAM/DRAM bandwidth limits.
- `acornfb_vidc20_find_pll()` searches `(v, r)` PLL values for a target pixel clock.
- `acornfb_vidc20_find_rates()` chooses the pixel clock divisor, FIFO preload, and final PLL control word for a `struct vidc_timing`.

## Control Flow
The helpers first classify whether VRAM or DRAM is driving the display, then choose allowable limits and FIFO depths from that state. The PLL helper iterates candidate divisors until it finds the lowest clock error, and the rate helper combines that with divisor encoding and FIFO policy.

## Dependencies
Depends on framebuffer mode structures, external `current_par` state, and VIDC20 control-bit definitions supplied elsewhere in the Acorn video stack.

## Integration Points
Consumed by the Acorn framebuffer driver when validating and programming display modes.

## Risks
These calculations directly determine display timings. Wrong limits or PLL math can produce unstable video or overrun memory bandwidth.

## Test/Build Signals
Build coverage comes from framebuffer users. Runtime signals are correct mode validation and stable display output at requested timings.
