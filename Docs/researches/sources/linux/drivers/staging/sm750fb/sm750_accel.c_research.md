# Research: sources/linux/drivers/staging/sm750fb/sm750_accel.c

## Purpose
`sm750_accel.c` implements 2D drawing-engine operations for the SM750 framebuffer driver. It programs drawing engine registers for initialization, pixel format, rectangle fill, screen-to-screen copy, and monochrome image blit.

## Important APIs/Data Structures
Public functions are `sm750_hw_de_init()`, `sm750_hw_set2dformat()`, `sm750_hw_fillrect()`, `sm750_hw_copyarea()`, and `sm750_hw_imageblit()`. The file uses `struct lynx_accel` for drawing engine register base pointers and function callbacks. Internal helpers `write_dpr()`, `read_dpr()`, and `write_dp_port()` wrap MMIO register and data-port writes.

## Control Flow
Initialization enables masks, configures stretch format defaults, disables clipping and transparency, and clears transparency control bits. Format selection updates the pixel-format bits used by the engine. Fill, copy, and imageblit first wait for engine readiness through `accel->de_wait()`, then write source/destination base, pitch, window width, coordinates, dimensions, colors, and control command bits. Copy handles overlapping source/destination regions by selecting bottom-to-top or right-to-left coordinates. Image blit streams monochrome source data to the engine data port line by line.

## Dependencies
The file depends on Linux MMIO helpers and framebuffer types, plus `sm750.h` and `sm750_accel.h`. Register offsets and bit fields are defined in `sm750_accel.h`; the engine wait function is supplied by `sm750_hw.c`.

## Integration Points
`sm750.c` installs these functions into `sm750_dev->accel` during PCI probe and calls them from fbdev accelerated operations. `sm750_hw.c` initializes engine base addresses, selects the wait function, resets the engine, and calls `de_init`.

## Risks
The code assumes pitches are divisible by bytes per pixel and that MMIO writes are accepted after `de_wait()`. `sm750_hw_imageblit()` casts potentially unaligned byte buffers to `unsigned int *`, which can be risky on strict-alignment architectures. The acceleration callbacks are invoked under a spinlock in `sm750.c`, so long busy waits can affect latency.

## Test/Build Signals
Build validation requires successful compilation with the SM750 driver. Runtime validation includes fbdev accelerated rectangle fills, console scroll/copy operations, monochrome text/image blits, overlapping copy correctness, and lack of drawing-engine timeout messages.
