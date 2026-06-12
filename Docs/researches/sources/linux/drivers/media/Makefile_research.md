# Research: sources/linux/drivers/media/Makefile

## Purpose
This Makefile orders and gates the media subsystem build. It ensures dependency-sensitive subdirectories are linked in a stable order and conditionally includes core and driver directories based on Kconfig symbols.

## Important APIs/Data Structures
The key build variables are `obj-y` and `obj-$(CONFIG_...)`. Important targets include `i2c/`, `tuners/`, `dvb-frontends/`, `mc/`, `v4l2-core/`, `dvb-core/`, `rc/`, `cec/`, common bus driver directories, and `radio/`.

## Control Flow
I2C and tuner drivers are visited first so built-in users can resolve ancillary dependencies. DVB frontends follow when `DVB_CORE` is enabled. The media controller core is linked only when `CONFIG_MEDIA_CONTROLLER=y` and `CONFIG_MEDIA_SUPPORT` allows it. V4L2, DVB, RC, CEC, common platform/PCI/USB/MMC/FireWire/SPI/test directories, and radio drivers are then included according to their symbols.

## Dependencies
The file depends on Kconfig symbols from `drivers/media/Kconfig` and the CEC/RC Kconfig files. It assumes lower-level subdirectories provide their own Makefiles and additional configuration gates.

## Integration Points
This is the build counterpart to the top-level media Kconfig. It connects `CONFIG_CEC_CORE` to the `drivers/media/cec/` subtree and links `rc/` unconditionally because that subtree contains both core and driver pieces. It also establishes the order needed by built-in media drivers that depend on I2C ancillary code.

## Risks
Changing object order can break built-in link dependencies. Overly broad `obj-y` directory traversal can surface build errors in disabled subtrees if their local Makefiles are not properly gated. Misgating `cec/` or `rc/` can break standalone CEC/RC configurations.

## Test/Build Signals
Build signals include successful media subsystem compilation for built-in and module configurations, especially with `CONFIG_CEC_CORE`, `CONFIG_VIDEO_DEV`, `CONFIG_DVB_CORE`, and `CONFIG_MEDIA_CONTROLLER` toggled. Link-order regressions usually show up as unresolved symbols in built-in media builds.
