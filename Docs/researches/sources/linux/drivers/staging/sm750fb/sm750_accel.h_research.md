# Research: sources/linux/drivers/staging/sm750fb/sm750_accel.h

## Purpose
`sm750_accel.h` defines the SM750 drawing-engine register map, command bits, raster operation constants, direction constants, and prototypes for acceleration operations implemented in `sm750_accel.c`.

## Important APIs/Data Structures
Key constants include `HW_ROP2_COPY`, `HW_ROP2_XOR`, drawing engine base/data-port offsets, and register offsets such as `DE_SOURCE`, `DE_DESTINATION`, `DE_DIMENSION`, `DE_CONTROL`, `DE_PITCH`, `DE_STRETCH_FORMAT`, `DE_WINDOW_SOURCE_BASE`, and `DE_WINDOW_DESTINATION_BASE`. It also declares `sm750_hw_de_init()`, `sm750_hw_set2dformat()`, `sm750_hw_fillrect()`, `sm750_hw_copyarea()`, and `sm750_hw_imageblit()`.

## Control Flow
The header has no executable control flow. Its bit definitions drive how the implementation builds control words for bitblt, rectangle fill, host write, pixel format selection, transparency, clipping, and direction-sensitive copy operations.

## Dependencies
The prototypes use `struct lynx_accel` from `sm750.h` and Linux integer types such as `u32`. Register bit definitions use `BIT()`, supplied by kernel headers in the including translation units.

## Integration Points
`sm750_accel.c` includes this header to program the engine. `sm750_hw.c` uses the base address constants to locate drawing-engine registers within MMIO and initializes/reset-waits the engine. `sm750.c` uses `HW_ROP2_COPY` and `HW_ROP2_XOR` when translating fbdev drawing operations to hardware operations.

## Risks
The header exposes raw register fields with no type safety. Some comments still reference older chip variants, so future changes must distinguish which constants are valid for SM750 versus compatible chips. Parameter names in comments differ from function prototypes in a few places, which can mislead readers.

## Test/Build Signals
Build signals include matching prototypes between this header and `sm750_accel.c`. Runtime signals include correct accelerated drawing behavior and engine wait completion across all supported bpp modes.
