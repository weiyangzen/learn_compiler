# Research: sources/linux/drivers/soc/amlogic/meson-canvas.c

## Purpose
Implements the Amlogic Meson canvas allocator/configurator. Canvas entries describe memory layout parameters consumed by video/display hardware.

## Important APIs/data structures
The private `struct meson_canvas` stores the MMIO base, spinlock, 256-entry usage bitmap, and endianness capability. Exported APIs are `meson_canvas_get()`, `meson_canvas_alloc()`, `meson_canvas_config()`, and `meson_canvas_free()`.

## Control flow
Consumers locate the canvas device through the `amlogic,canvas` phandle. Allocation scans the `used` array under a spinlock. Configuration checks that the selected index is allocated and that requested endianness is supported, writes LUT low/high/address registers, then reads back to flush. Free clears the allocation bit under the same lock.

## Dependencies
Depends on platform/OF APIs, MMIO accessors, exported Amlogic canvas header declarations, and DT compatibles indicating whether endianness is supported.

## Integration points
Video, VPU, decoder, and display drivers use the exported canvas API to reserve and program canvas indices. The platform driver binds to `amlogic,meson8-canvas`, `amlogic,meson8b-canvas`, `amlogic,meson8m2-canvas`, and `amlogic,canvas`.

## Risks
The caller supplies an 8-bit index; invalid unallocated indexes are rejected but there is no higher-level owner tracking. Hardware field packing assumes alignment/rounding by 8 bytes. Probe deferral is only possible when the platform device is missing, not when `drvdata` is unexpectedly unset.

## Test/build signals
Build signal is successful export resolution for canvas consumers. Runtime signals include successful phandle lookup, allocation/free cycles, and correct video buffer display after `meson_canvas_config()`.
