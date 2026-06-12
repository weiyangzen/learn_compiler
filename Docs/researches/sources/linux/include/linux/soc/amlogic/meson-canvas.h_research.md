# Research: sources/linux/include/linux/soc/amlogic/meson-canvas.h

## Purpose
Defines the public Amlogic Meson canvas API used by display and video blocks to allocate and configure hardware canvas entries describing buffer layout.

## Important APIs/Data Structures
Constants describe wrap mode, block mode, and endian swapping. Opaque `struct meson_canvas` is managed through `meson_canvas_get()`, `meson_canvas_alloc()`, `meson_canvas_free()`, and `meson_canvas_config()`.

## Control Flow
A consumer obtains the canvas provider, allocates an index, configures DMA address, dimensions, wrap, block mode, and endian parameters, then frees the index when the hardware no longer references it.

## Dependencies
Depends on `struct device`, DMA-style physical addresses, and the Meson canvas provider implementation.

## Integration Points
Video decoders, display engines, and graphics pipelines pass canvas indexes to hardware as buffer descriptors. Device lookup and probe ordering determine whether a canvas handle is available.

## Risks
Wrong dimensions, block mode, or endian settings corrupt displayed or decoded buffers. Canvas indexes are limited resources, so leaks can block later allocations.

## Test/Build Signals
Build signals are Meson media/display users compiling. Runtime signals include successful allocation/configuration, correct image layout for linear and tiled modes, and no stale index use after free.
