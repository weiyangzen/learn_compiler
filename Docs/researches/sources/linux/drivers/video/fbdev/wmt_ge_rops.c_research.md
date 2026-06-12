# Research: sources/linux/drivers/video/fbdev/wmt_ge_rops.c

## Purpose
This file provides optional hardware-accelerated fbdev raster operations for the WonderMedia Graphics Engine. It implements fill rectangle, copy area, and synchronization helpers that framebuffer drivers can plug into `fb_ops`.

## Important APIs/Data Structures
The externally exported APIs are `wmt_ge_fillrect()`, `wmt_ge_copyarea()`, and `wmt_ge_sync()`. A single global `regbase` stores the mapped GE register block, so only one engine instance is supported. Internal register offset macros describe command, depth, ROP, source/destination geometry, pattern color, enable, interrupt, and status registers. The OF match table accepts `"wm,prizm-ge-rops"`.

## Control Flow
Platform probe rejects a second engine, maps the MMIO resource, enables the engine, and leaves `regbase` available for exported operations. `wmt_ge_fillrect()` checks fb running state, resolves true/direct-color pseudo palette entries, expands the pixel value to a hardware pattern, waits for any pending operation through `fb_sync`, writes destination geometry, pattern color, command, ROP code, and fires the engine. `wmt_ge_copyarea()` similarly syncs, writes source and destination geometry, selects copy ROP `0xcc`, and fires. `wmt_ge_sync()` busy-waits on status bit 2 for up to 5,000,000 loops.

## Dependencies
The code uses platform-device resource mapping, OF matching, fbdev data structures, MMIO accessors, and `cpu_relax()`. It depends on callers providing coherent `fb_info` geometry and `fix.smem_start`.

## Integration Points
`wmt_ge_rops.h` lets framebuffer drivers use these functions when `CONFIG_FB_WMT_GE_ROPS` is enabled, or fall back to system software operations otherwise. `wm8505fb.c` is a direct consumer in this file group.

## Risks
The global register base prevents multiple independent GE devices. The sync path is a CPU busy-wait with a fixed loop count and no scheduling. Rectangle dimensions are written as `width - 1`/`height - 1`, so zero-sized requests would underflow if passed in. Unsupported pixel depths warn once and produce pattern zero.

## Test/Build Signals
Build signals include exported GPL symbols, `module_platform_driver`, and `MODULE_DEVICE_TABLE(of, ...)`. Runtime signals are successful GE platform probe, accelerated `fb_fillrect`/`fb_copyarea` operations, and `fb_sync` returning zero instead of `-EBUSY`.
