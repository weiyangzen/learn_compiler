# Research: sources/linux/drivers/staging/most/dim2/sysfs.h

## Purpose
This header defines the small DIM2 MediaLB sysfs container type used by the platform driver.

## Important APIs and Data Structures
`struct medialb_bus` currently contains one `struct kobject kobj_group`. The include guard and `<linux/kobject.h>` dependency make the type available to `dim2.c`.

## Control Flow
The header has no executable control flow. `dim2.c` embeds `struct medialb_bus` in `struct dim2_hdm` and defines actual sysfs attributes and groups locally.

## Dependencies
It depends on Linux kobject definitions. It is local to the DIM2 driver and not a public kernel API.

## Integration Points
The type is part of the DIM2 device private data. The visible sysfs state attribute in `dim2.c` reports MediaLB lock state using the HAL.

## Risks
The structure is currently minimal; expanding it requires auditing lifetime and kobject initialization/release paths. It should remain aligned with the sysfs groups actually registered by the platform driver.

## Test and Build Signals
Build signals include `dim2.c` compiling with the embedded `bus` member. Runtime signals include the DIM2 driver's sysfs group creation and readable `state` attribute on the platform device.
