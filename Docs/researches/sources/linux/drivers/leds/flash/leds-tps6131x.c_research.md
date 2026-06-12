# Research: sources/linux/drivers/leds/flash/leds-tps6131x.c

## Purpose
This driver supports TI TPS61310/TPS61311 flash LED controllers. It presents the controller as one flash-capable LED class device and also registers a V4L2 flash device for camera flash integration.

## Important APIs/Data Structures
`struct tps6131x` stores regmap, optional reset GPIO, channel enable flags, current limits, a delayed torch watchdog refresh, one `led_classdev_flash`, and a `v4l2_flash` handle. `struct tps6131x_timer_config` maps supported hardware timeout encodings. `flash_ops` implements brightness, strobe, timeout, and fault callbacks.

## Control Flow
`probe()` allocates state, parses firmware properties, initializes regmap and reset GPIO, resets and initializes hardware registers, registers the LED flash class device, then initializes V4L2 flash. Firmware parsing reads `led-sources`, torch/flash current maxima, timeout, and `ti,valley-current-limit`, then derives aggregate channel limits and step sizes. Torch brightness distributes current across enabled channels, programs register 0, enters torch mode, and schedules watchdog refresh. Flash brightness programs channel current registers; strobe enters flash mode and toggles software flash trigger bits. Remove releases V4L2 and cancels delayed work.

## Dependencies
It depends on I2C, regmap with precious status registers, GPIO descriptors, firmware node properties, LED flash class, LED core, delayed work, mutexes, and V4L2 flash LED class.

## Integration Points
The LED child node supplies naming and flash constraints. LED sysfs exposes torch and flash controls; V4L2 camera users can request external strobe through `v4l2_flash_init()`.

## Risks
Register 0-3 writes are order-sensitive, so missed locking can create unwanted flash or torch transitions. Precious fault/status registers clear on read and bypass cache. Unsupported timeout values are rounded, which can surprise consumers expecting exact firmware values.

## Test/Build Signals
A useful build signal is clean compilation with LED flash and V4L2 flash enabled. Runtime validation should cover firmware parsing for each channel combination, torch watchdog refresh beyond 13 seconds, strobe on/off, rounded timeout reporting, fault reads, and V4L2 external strobe setup/release.
