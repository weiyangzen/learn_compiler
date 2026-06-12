# Research: sources/linux/drivers/media/v4l2-core/Makefile

## Purpose

This Makefile builds the V4L2 core library objects and optional helper modules. It assembles the main `videodev` object, the `tuner` object, and Kconfig-controlled helper objects such as async registration, CCI, fwnode, codec helpers, mem2mem, flash, ISP, and VP9/H264/JPEG helpers.

## Important APIs/Data Structures

- `ccflags-y` adds include paths for `drivers/media/dvb-frontends` and `drivers/media/tuners`, which are needed by tuner-related core code.
- `tuner-objs := tuner-core.o` builds `tuner.o` from the tuner core source.
- `videodev-objs` aggregates the base V4L2 core pieces: device registration, ioctl dispatch, device/fh/event/subdev/common handling, and controls core/API/request/definitions.
- Conditional `videodev-$(CONFIG_...)` additions include compat ioctl, media-controller support, SPI/I2C helpers, and tracepoints in the main `videodev` object.
- `obj-$(CONFIG_...)` entries build optional standalone helper objects/modules and finally `v4l2-dv-timings.o videodev.o` under `CONFIG_VIDEO_DEV`.

## Control Flow

- Kbuild evaluates `videodev-objs` first to define the baseline composite object for `videodev.o`.
- Feature-specific files are appended to `videodev` when their config symbols are enabled, preserving the main V4L2 device module boundary.
- Standalone helper modules are built through `obj-$(CONFIG_V4L2_*)` and `obj-$(CONFIG_VIDEO_TUNER)`.
- The comments require `obj-*` blocks to remain sorted by Kconfig symbol name, providing a maintenance rule for future additions.

## Dependencies

- Kconfig symbols from `v4l2-core/Kconfig` and broader kernel symbols such as `CONFIG_COMPAT`, `CONFIG_MEDIA_CONTROLLER`, `CONFIG_SPI`, `CONFIG_TRACEPOINTS`, and `CONFIG_VIDEO_DEV`.
- Source files in the same directory, including the listed `tuner-core.c`, `v4l2-async.c`, `v4l2-cci.c`, and `v4l2-common.c`.
- Header search paths for tuner and DVB frontend attach APIs used by `tuner-core.c`.

## Integration Points

- `CONFIG_VIDEO_DEV` controls the central `videodev.o` build, which contains `v4l2-common.o` and the core ioctl/control/subdev infrastructure.
- `CONFIG_VIDEO_TUNER` builds `tuner.o`, whose implementation is `tuner-core.o`.
- `CONFIG_V4L2_ASYNC` and `CONFIG_V4L2_CCI` map directly to `v4l2-async.o` and `v4l2-cci.o`, matching their exported symbols.
- Media drivers outside this directory rely on these object/module names when selecting helper symbols.

## Risks

- Missing a source file from `videodev-objs` can create link failures for exported V4L2 core helpers.
- Moving a helper between `videodev-*` and `obj-*` changes module boundaries and symbol availability.
- Include path changes can break tuner attach code that depends on tuner and DVB frontend headers outside `v4l2-core`.
- The alphabetical-by-Kconfig convention is manual; unsorted additions increase maintenance friction and can hide duplicate or misplaced entries.

## Test/Build Signals

- Build signal: `CONFIG_VIDEO_DEV=y/m` should build `v4l2-dv-timings.o` and `videodev.o` with `v4l2-common.o` included.
- Module signal: enabling `CONFIG_VIDEO_TUNER`, `CONFIG_V4L2_ASYNC`, or `CONFIG_V4L2_CCI` should produce `tuner.o`, `v4l2-async.o`, or `v4l2-cci.o` respectively.
- Link signal: configs with compat, media controller, SPI, tracepoints, or I2C should pull the corresponding `videodev-*` additions into the composite object.
