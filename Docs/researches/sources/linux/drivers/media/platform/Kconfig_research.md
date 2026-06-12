# Research: sources/linux/drivers/media/platform/Kconfig

## Purpose
This Kconfig file defines the top-level menu for Linux media platform drivers. It gates platform-specific media support behind `MEDIA_PLATFORM_DRIVERS`, splits selectable driver families into V4L, SDR, DVB, and memory-to-memory categories, and includes the per-vendor platform Kconfig fragments.

## Important APIs/Data Structures
The important symbols are `MEDIA_PLATFORM_DRIVERS`, `V4L_PLATFORM_DRIVERS`, `SDR_PLATFORM_DRIVERS`, `DVB_PLATFORM_DRIVERS`, and `V4L_MEM2MEM_DRIVERS`. It also declares ancillary drivers `VIDEO_MEM2MEM_DEINTERLACE` and `VIDEO_MUX`, which select core V4L2, media-controller, videobuf2, regmap, fwnode, and multiplexer dependencies.

## Control Flow
Kconfig evaluation starts with `menuconfig MEDIA_PLATFORM_DRIVERS`. If enabled, subordinate category symbols become visible. The file then exposes ancillary driver symbols and sources vendor Kconfig files in alphabetical order, including the Allegro DVT and Amlogic fragments researched in this group.

## Dependencies
The category symbols depend on broader media support options such as `MEDIA_SDR_SUPPORT`, `MEDIA_DIGITAL_TV_SUPPORT`, and `VIDEO_DEV`. Ancillary drivers add `HAS_DMA`, `OF`, `MEDIA_CONTROLLER`, `VIDEO_V4L2_SUBDEV_API`, `V4L2_FWNODE`, `REGMAP`, `MULTIPLEXER`, `V4L2_MEM2MEM_DEV`, and `VIDEOBUF2_DMA_CONTIG`.

## Integration Points
This file is the entry point through which `drivers/media/platform/allegro-dvt/Kconfig` and `drivers/media/platform/amlogic/Kconfig` join the media build configuration. The category symbols are consumed by downstream driver Kconfig files to decide whether V4L2 platform or memory-to-memory drivers are selectable.

## Risks
Ordering matters because the file explicitly asks platform driver sources to stay alphabetically sorted. Misplacing a new `source` line can create maintainability churn. Another risk is accidentally making platform drivers visible without the correct category dependency, which could expose options on unsupported configurations.

## Test/Build Signals
Build coverage is indicated by successful Kconfig parsing with `MEDIA_SUPPORT` enabled. `VIDEO_ALLEGRO_DVT` should only become selectable through `V4L_MEM2MEM_DRIVERS`, and `VIDEO_C3_ISP` should appear through the Amlogic include chain when its own dependencies are satisfied.
