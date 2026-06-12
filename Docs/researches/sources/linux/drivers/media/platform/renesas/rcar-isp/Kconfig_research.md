# Research: sources/linux/drivers/media/platform/renesas/rcar-isp/Kconfig

## Purpose
This Kconfig entry defines the build option for the Renesas R-Car ISP channel selector driver. It makes the driver selectable as built-in or module and records its media, firmware-node, reset, OF, and platform-driver prerequisites.

## Important APIs/data structures
- `config VIDEO_RCAR_ISP` is a tristate option named "R-Car Image Signal Processor (ISP)".
- Dependencies require `V4L_PLATFORM_DRIVERS`, `VIDEO_DEV`, `OF`, and either `ARCH_RENESAS` or `COMPILE_TEST`.
- Selected symbols are `MEDIA_CONTROLLER`, `VIDEO_V4L2_SUBDEV_API`, `RESET_CONTROLLER`, and `V4L2_FWNODE`.
- The help text documents the module name as `rcar-isp`.

## Control flow
There is no executable control flow. During configuration, enabling `VIDEO_RCAR_ISP` pulls in the selected media infrastructure and allows the Makefile to build `rcar-isp.o`.

## Dependencies
The entry depends on the V4L2 platform-driver menu, OF device-tree support, Renesas architecture or compile-test builds, media-controller graph support, V4L2 subdevice APIs, reset-controller APIs, and V4L2 fwnode endpoint parsing.

## Integration points
This option connects the Gen4 ISP channel selector implementation in `csisp.c` to the kernel media build. It is expected to be selected alongside CSI-2 and VIN support for R-Car camera pipelines using ISP routing.

## Risks
Missing selected symbols would break compilation because `csisp.c` uses media entities, V4L2 async subdevs, reset controls, and fwnode graph helpers. The option does not directly select CSI-2 or VIN, so complete pipelines still rely on board configuration enabling companion drivers.

## Test/build signals
Configuration signals are visibility under media platform drivers and generation of `CONFIG_VIDEO_RCAR_ISP=y` or `m`. Build success should produce either a built-in object or the `rcar-isp` module from `csisp.o`.
