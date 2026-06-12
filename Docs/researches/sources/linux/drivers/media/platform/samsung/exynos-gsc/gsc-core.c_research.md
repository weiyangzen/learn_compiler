# Research: sources/linux/drivers/media/platform/samsung/exynos-gsc/gsc-core.c

## Purpose

This file is the core implementation of the Samsung Exynos G-Scaler driver. It defines supported pixel formats, reusable format/crop/scaling/control helpers, DMA address preparation, interrupt handling, hardware variant data, platform probe/remove, and runtime PM for the V4L2 mem2mem scaler pipeline.

## Important APIs/Data Structures

- `gsc_formats[]` lists RGB/YUV packed, planar, multiplanar, and tiled V4L2 formats.
- Format helpers include `get_format()`, `find_fmt()`, `gsc_enum_fmt()`, `gsc_try_fmt_mplane()`, and `gsc_g_fmt_mplane()`.
- Scaling helpers include `gsc_cal_prescaler_ratio()`, `gsc_check_src_scale_info()`, `gsc_check_scaler_ratio()`, and `gsc_set_scaler_info()`.
- Control helpers create and handle rotate, hflip, vflip, and alpha controls.
- Variant tables describe Exynos5, 5250, 5420, and 5433 limits, clocks, and entity counts.

## Control Flow

Probe allocates `struct gsc_dev`, obtains the OF alias ID, selects variant data, maps registers, gets/enables clocks, requests IRQ, registers the V4L2 device and mem2mem node, resets hardware, sets DMA segment limits, and enables runtime PM. Format and selection helpers are called by mem2mem ioctl paths in the companion file. IRQ completion clears hardware state, handles suspend handoff, and finishes the current mem2mem job. Runtime suspend waits for pending jobs before disabling clocks.

## Dependencies

The file depends on Linux platform, clock, IRQ, PM runtime, OF, IO, and V4L2 APIs; `gsc-core.h` for shared structures; `gsc-regs.h`/`gsc-regs.c` for register helpers; and `gsc-m2m.c` for mem2mem registration/job finish.

## Integration Points

Device-tree compatibles select `gsc_driverdata`. The V4L2 mem2mem layer invokes exported helpers for format negotiation, controls, address preparation, and scaler setup. Hardware register operations are delegated to `gsc_hw_*` helpers declared in the header.

## Risks

Scaling and crop constraints are hardware-specific and can silently modify user rectangles. The IRQ handler relies on `ST_M2M_PEND` and context state bits for correct job completion and suspend behavior. Clock enable error unwinding must match the number of clocks per variant. DMA address preparation assumes contiguous memory for single-plane multi-component formats.

## Test/Build Signals

Build signals include successful linkage with `gsc-m2m.o` and `gsc-regs.o`. Runtime signals include probe on supported Exynos compatibles, V4L2 format enumeration, valid scaling/rotation control behavior, frame-done IRQ completion, runtime suspend/resume without `-EAGAIN`, and clean module removal.
