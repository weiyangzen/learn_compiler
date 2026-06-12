# Research: sources/linux/drivers/gpu/drm/loongson/lsdc_benchmark.h

## Purpose
Declares the Loongson debug benchmark entry point.

## Important APIs/Data Structures
Exposes `lsdc_show_benchmark_copy(struct lsdc_device *ldev, struct drm_printer *p)` and includes `lsdc_drv.h` for driver types.

## Control Flow
No runtime control flow is present.

## Dependencies
Depends on the central driver header and DRM printer type visibility through included headers.

## Integration Points
Used by `lsdc_debugfs.c` to expose memory copy benchmarking through debugfs.

## Risks
The header couples benchmark code to full driver state through `lsdc_drv.h`.

## Test/Build Signals
Compile-time signal is successful call from debugfs code. Runtime signal is benchmark output when the debugfs node is read.
