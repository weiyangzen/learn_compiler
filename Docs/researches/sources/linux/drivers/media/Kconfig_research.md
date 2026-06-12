# Research: sources/linux/drivers/media/Kconfig

## Purpose
This Kconfig file is the top-level configuration menu for the Linux media subsystem. It intentionally sources RC and CEC support before `MEDIA_SUPPORT` because those subsystems can be enabled independently of the broader multimedia stack.

## Important APIs/Data Structures
The important configuration symbols are `MEDIA_SUPPORT`, `MEDIA_SUPPORT_FILTER`, `MEDIA_SUBDRV_AUTOSELECT`, media-type selectors such as `MEDIA_CAMERA_SUPPORT`, `MEDIA_DIGITAL_TV_SUPPORT`, `MEDIA_PLATFORM_SUPPORT`, core API selectors such as `VIDEO_DEV`, `MEDIA_CONTROLLER`, `DVB_CORE`, and ancillary controls such as `MEDIA_HIDE_ANCILLARY_SUBDRV` and `MEDIA_ATTACH`.

## Control Flow
Kconfig evaluation first imports `drivers/media/rc/Kconfig` and `drivers/media/cec/Kconfig`, then exposes the `MEDIA_SUPPORT` menu. If `MEDIA_SUPPORT` is enabled, the file opens menus for device types, core APIs, V4L2, media controller, DVB, media drivers, common options, and ancillary drivers, sourcing lower-level Kconfig files only under the relevant conditions.

## Dependencies
The main menu depends on `HAS_IOMEM`. Specific options depend on I2C availability, module support, selected media types, `VIDEOBUF2_CORE`, `CRC32`, and `COMPILE_TEST`/`EXPERT`-style filtering indirectly through sourced files.

## Integration Points
This file drives which media subtrees are visible and which core libraries are selected for the Makefile layer. It links CEC and RC into the overall media configuration while allowing them to remain outside `MEDIA_SUPPORT`. It also feeds the build decisions in `drivers/media/Makefile` through symbols such as `VIDEO_DEV`, `DVB_CORE`, `MEDIA_CONTROLLER`, and `CEC_CORE`.

## Risks
Moving the CEC/RC sources under `MEDIA_SUPPORT` would remove independent CEC/RC builds. Incorrect defaults or filters can hide necessary drivers, while over-selecting ancillary I2C/SPI/tuner drivers can increase kernel size. Dependency mistakes can produce invalid built-in/module combinations, particularly around I2C and DVB/V4L2 core availability.

## Test/Build Signals
Useful signals are successful `olddefconfig`, `menuconfig`, and media-only builds for filtered and unfiltered configurations. Config combinations with CEC-only, RC-only, V4L2-only, DVB-only, and platform-media builds should expose the intended menus and produce matching object directories in the media Makefile.
