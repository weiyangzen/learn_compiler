# Research: sources/linux/include/media/drv-intf/renesas-ceu.h

## Purpose
This header defines platform data for the Renesas CEU camera capture interface, especially static descriptions of up to two asynchronous subdevices.

## Important APIs/Data Structures
- `CEU_MAX_SUBDEVS` limits platform-described subdevices to two.
- `struct ceu_async_subdev` stores bus flags, bus width, bus shift, I2C adapter ID, and I2C address.
- `struct ceu_platform_data` stores the number of subdevices and the fixed subdevice array.

## Control Flow
Board or platform code fills `ceu_platform_data`. During probe the CEU driver reads the subdevice descriptors, creates async matches or I2C clients, and configures bus width/shift and signal flags before capture.

## Dependencies
The header has no includes and uses only primitive integer types available in kernel C contexts.

## Integration Points
It connects non-device-tree or board-file platform descriptions with the Renesas CEU V4L2 capture driver and its sensor subdevices.

## Risks
`num_subdevs` must not exceed `CEU_MAX_SUBDEVS`. Bus width/shift and flags must match the sensor wiring or image data will be misaligned. I2C adapter/address values are platform-specific and can fail probe if stale.

## Test/Build Signals
Build coverage is platform data users and the CEU driver. Runtime tests should probe with one and two subdevices, validate async binding, capture with each bus width/shift, and reject invalid subdevice counts.
