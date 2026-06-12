# Research: sources/linux/drivers/media/platform/samsung/exynos4-is/mipi-csis.h

## Purpose
This header defines public constants for the Samsung MIPI-CSIS receiver driver. It provides driver names, entity limits, lane limits, pad indices, and default frame dimensions.

## Important APIs/Data Structures
There are no function prototypes or structures in this header. Important constants include `CSIS_DRIVER_NAME`, `CSIS_SUBDEV_NAME`, `CSIS_MAX_ENTITIES`, `CSIS0_MAX_LANES`, `CSIS1_MAX_LANES`, `CSIS_PAD_SINK`, `CSIS_PAD_SOURCE`, `CSIS_PADS_NUM`, and default pixel width/height values.

## Control Flow
The header does not implement control flow. Its pad constants guide `mipi-csis.c` subdev pad initialization and `media-dev.c` media link creation.

## Dependencies
The header is self-contained and does not include other headers. It is included by the CSIS implementation and media-device integration code.

## Integration Points
`media-dev.c` uses `CSIS_MAX_ENTITIES`, `CSIS_PAD_SINK`, and `CSIS_PAD_SOURCE` to store registered CSIS subdevices and create links from sensors to CSIS and from CSIS to downstream hosts. `mipi-csis.c` uses default dimensions and pad counts during subdev setup.

## Risks
Lane limits are hardware-instance constants, but enforcement happens in `mipi-csis.c` using device-tree `bus-width`; mismatch between DT and these constants can cause probe failure. Because there are no declarations, any exported CSIS behavior is through platform driver registration and media subdev registration rather than a direct C API.

## Test/Build Signals
Compile tests ensure constants are available to both CSIS and media-device code. Runtime media graphs should expose two-pad CSIS entities and reject unsupported entity or lane counts.
