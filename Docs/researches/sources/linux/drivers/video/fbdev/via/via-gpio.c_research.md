# Research: sources/linux/drivers/video/fbdev/via/via-gpio.c

## Purpose
`via-gpio.c` exposes selected VIA display-port pins as a Linux GPIO controller. It is mainly used for ports configured in GPIO mode, including OLPC camera power/reset lines.

## Important APIs/Data Structures
Important structures are private `viafb_gpio`, `viafb_gpio_cfg`, the `viafb_all_gpios[]` hardware pin table, `viafb_gpio_config`, and `viafb_gpio_table` for `viafb-camera` GPIO lookup. Public module-facing APIs are `viafb_gpio_init()` and `viafb_gpio_exit()`.

## Control Flow
Probe receives `viafb_dev` platform data, scans `vdev->port_cfg` for ports in `VIA_MODE_GPIO`, maps configured ports to known GPIO entries, enables each port pair, registers a dynamic-base `gpio_chip`, adds the lookup table, and registers PM hooks. GPIO get/set/direction callbacks read or update VIA sequencer registers under `reg_lock`. Remove unregisters PM hooks and the gpiochip, disables enabled port pairs, and clears `ngpio`.

## Dependencies
It depends on Linux GPIO, gpiod lookup tables, platform devices, spinlocks, `linux/via-core.h`, and `via-gpio.h`.

## Integration Points
`via-core.c` creates the `viafb-gpio` platform device and calls `viafb_gpio_init/exit()`. GPIO lookup integrates with the optional VIA camera subdevice. Port configuration is shared with `via_i2c.c`, so a port is either GPIO or I2C by mode.

## Risks
The code uses a single static controller instance and assumes paired enable bits. Input direction comments admit uncertainty. `gpiod_add_lookup_table()` is not mirrored by a remove call in this file.

## Test/Build Signals
Build requires GPIO subsystem support. Runtime tests should inspect registered GPIO names, toggle configured pins, verify no GPIOs are exposed when all ports are I2C, and resume from suspend to confirm port-enable restoration.
