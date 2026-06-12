# Research: sources/linux/drivers/media/platform/samsung/exynos-gsc/gsc-core.h

## Purpose

This header is the shared contract for the Exynos G-Scaler driver. It defines constants, state flags, color/datapath enums, core device/context/frame structures, variant limits, helper prototypes, inline state/register helpers, and hardware programming declarations used by `gsc-core.c`, `gsc-m2m.c`, and `gsc-regs.c`.

## Important APIs/Data Structures

- `struct gsc_fmt`, `struct gsc_frame`, `struct gsc_addr`, and `struct gsc_scaler` describe pixel format, frame geometry, DMA addresses, and scaling ratios.
- `struct gsc_dev` stores platform device state, clocks, MMIO, IRQ waitqueue, mem2mem device, locks, and flags.
- `struct gsc_ctx` stores per-file source/destination frames, controls, paths, scaler state, and V4L2 file handle.
- `struct gsc_variant` and related pixel-limit structs encode hardware limits.
- Inline helpers cover state locking, format classification, IRQ status/clear, enable control, and queue-type-to-frame mapping.

## Control Flow

The mem2mem open path allocates a `gsc_ctx` and initializes fields declared here. Format, crop, control, and scaler helpers update `gsc_frame` and `gsc_scaler`. Job setup calls `gsc_hw_*` register helpers, while IRQ and PM paths use state flags and waitqueues declared in these structures.

## Dependencies

The header depends on Linux spinlock, PM runtime, IO, and V4L2/vb2 headers, plus `gsc-regs.h` for register offsets and bit definitions. It declares functions implemented across the GSC composite object.

## Integration Points

This is the primary integration point among the GSC source files. It also exposes V4L2-facing helpers used by ioctl and queue code, while hardware-specific functions remain behind `gsc_hw_*` prototypes.

## Risks

State bits are shared between IRQ, mem2mem, and PM paths, so misuse can deadlock suspend or double-finish a job. Inline MMIO helpers assume register offsets and status bits from `gsc-regs.h` are valid. `ctx_get_frame()` only accepts multiplanar queue types; callers using single-planar constants get `-EINVAL`.

## Test/Build Signals

Build signals include successful compilation of all three GSC objects against these declarations. Runtime signals include correct mem2mem context state transitions, frame address programming, interrupt clearing, scaler setup, and runtime PM job drain behavior.
