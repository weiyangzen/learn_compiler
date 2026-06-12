# Research: sources/linux/drivers/media/platform/renesas/rcar-vin/Makefile

## Purpose
This Makefile declares the composite build target for the R-Car VIN driver and wires it to the `VIDEO_RCAR_VIN` Kconfig symbol.

## Important APIs/data structures
- `rcar-vin-objs = rcar-core.o rcar-dma.o rcar-v4l2.o` defines the three implementation objects linked into the driver.
- `obj-$(CONFIG_VIDEO_RCAR_VIN) += rcar-vin.o` includes the composite target when the Kconfig option is enabled.

## Control flow
There is no runtime control flow. Kbuild compiles the listed objects and links them into `rcar-vin.o` as built-in or module according to the tristate value.

## Dependencies
The file depends on Kbuild composite-object rules and on `CONFIG_VIDEO_RCAR_VIN` from the adjacent Kconfig file.

## Integration points
The Makefile integrates the VIN probe/media-graph logic in `rcar-core.c`, capture/DMA engine in `rcar-dma.c`, and video-node/ioctl logic in `rcar-v4l2.c` into one driver target.

## Risks
The three objects are tightly coupled through `rcar-vin.h`; omitting any one from the composite object would produce unresolved symbols or a nonfunctional driver. New VIN source files must be added to `rcar-vin-objs`.

## Test/build signals
Build signals are successful generation of `rcar-core.o`, `rcar-dma.o`, `rcar-v4l2.o`, and the final `rcar-vin.o` when `CONFIG_VIDEO_RCAR_VIN` is enabled.
