# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/clk/gk20a_devfreq.h

## Purpose
This header declares the GK20A-family devfreq interface and provides no-op stubs when devfreq support is disabled.

## Important APIs/Data Structures
It forward-declares `struct gk20a_devfreq` and declares `gk20a_devfreq_init`, `gk20a_devfreq_resume`, and `gk20a_devfreq_suspend` under `CONFIG_PM_DEVFREQ`. It includes `<linux/devfreq.h>` for devfreq types.

## Control Flow
With devfreq enabled, callers link to the implementation in `gk20a_devfreq.c`. Without it, init/resume/suspend return success immediately, allowing clock init paths to continue without dynamic frequency management.

## Dependencies
The declarations depend on `struct nvkm_clk` and `struct device` being visible from including translation units, plus the kernel devfreq header.

## Integration Points
GK20A, GM20B, and GP10B clock init code calls these functions unconditionally; the header shields those files from `CONFIG_PM_DEVFREQ` conditionals.

## Risks
The disabled `gk20a_devfreq_resume` stub takes `struct device dev` by value, unlike the enabled prototype and suspend stub which take `struct device *`. If a caller compiles this path, that signature mismatch can break builds or hide pointer misuse.

## Test/Build Signals
Build both with and without `CONFIG_PM_DEVFREQ`. The disabled configuration is especially important because the resume stub signature differs from the enabled declaration.
