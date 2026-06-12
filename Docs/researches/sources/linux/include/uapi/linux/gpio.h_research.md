# Research: sources/linux/include/uapi/linux/gpio.h

## Purpose
This header defines the Linux GPIO character-device UAPI. It includes current v2 line-info/request/config/event structures plus legacy v1 structures and ioctl numbers for chip information, line configuration, value access, line watches, and edge events.

## Important APIs and Data Structures
`struct gpiochip_info` describes a chip. The v2 ABI uses `gpio_v2_line_info`, `gpio_v2_line_request`, `gpio_v2_line_config`, `gpio_v2_line_config_attribute`, `gpio_v2_line_attribute`, `gpio_v2_line_values`, and `gpio_v2_line_event`. Flags in `enum gpio_v2_line_flag` describe direction, active-low, edge, bias, drive, debounce, and event clock. Legacy `gpioline_info`, `gpiohandle_request`, `gpiohandle_config`, `gpiohandle_data`, and `gpioevent_request` remain for v1 callers.

## Control Flow
Callers query chip info, inspect or watch line info, request one or more lines with configuration, then use the returned file descriptor to get/set values or read edge events. Reconfiguration is performed on the line file descriptor with the set-config ioctl.

## Dependencies
It includes `<linux/const.h>`, `<linux/ioctl.h>`, and `<linux/types.h>`.

## Integration Points
The ABI is implemented by GPIO character devices and consumed by GPIO tools and libraries. It replaces older sysfs GPIO control while preserving legacy v1 ioctls for existing software.

## Risks
The v1 and v2 structures are not interchangeable. Bit masks such as `mask` in line values must match requested offsets. Event-clock, debounce, and multi-line attributes may be unsupported by a controller, so callers must handle ioctl errors.

## Test and Build Signals
Build signals include UAPI header compilation and gpio tool builds. Runtime signals include successful chip/line info queries, line request file descriptors, stable get/set values, edge events with timestamps, and watched info-change notifications.
