# Research: sources/linux/drivers/gpio/gpio-stp-xway.c

## Purpose
This driver exposes the Lantiq XWAY Serial-To-Parallel controller as a GPIO output controller for external shift-register cascades. It supports up to three 8-bit groups and can reserve low-order bits for DSL/PHY hardware-driven LED activity rather than CPU GPIO ownership.

## Important APIs/Data Structures
`struct xway_stp` embeds `struct gpio_chip`, the MMIO base, configuration fields parsed from Device Tree, a software `shadow` output value, and a `reserved` mask for hardware-owned pins. GPIO callbacks are `xway_stp_get()`, `xway_stp_set()`, `xway_stp_dir_out()`, and `xway_stp_request()`. Register access is via raw `readl`/`writel` wrappers and `xway_stp_w32_mask()`.

## Control Flow
`xway_stp_probe()` allocates state, maps the register resource, fills the gpiochip, parses `lantiq,shadow`, `lantiq,groups`, `lantiq,dsl`, PHY ownership properties, and the `lantiq,rising` edge option. It enables the clock, calls `xway_stp_hw_init()`, and registers the gpiochip. `xway_stp_hw_init()` clears registers, applies group/edge/DSL/PHY settings, builds `reserved`, and enables FPI-timed automatic updates when any pins are hardware-driven.

## Dependencies
It depends on platform devices, Device Tree properties, `of_machine_is_compatible()`, clock management through `devm_clk_get_enabled()`, MMIO helpers, and gpiolib.

## Integration Points
The driver binds to `lantiq,gpio-stp-xway` and registers during `subsys_initcall`, making GPIOs available early. GPIO consumers request lines normally, but `xway_stp_request()` rejects pins reserved for DSL/PHY hardware.

## Risks
`shadow` updates are not protected by a lock, so concurrent GPIO operations may lose writes. `gc.ngpio = fls(groups) * 8` assumes group bits are contiguous from group 0. Hardware-driven reservation logic only rejects `gpio < 8`, while `reserved` encodes bits beyond the first byte, so the request filter may not cover all PHY-owned bits.

## Test/Build Signals
Build coverage requires `CONFIG_GPIOLIB`, OF, clock, and platform support. Runtime signals are successful probe logging `Init done`, valid MMIO/clock resources, and DT configurations that exercise one, two, and three shift-register groups plus hardware-reserved lines.
