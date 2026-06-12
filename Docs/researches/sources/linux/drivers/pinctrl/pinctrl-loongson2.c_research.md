# Research: sources/linux/drivers/pinctrl/pinctrl-loongson2.c

## Purpose

This file implements a Loongson2 platform pinctrl driver for selecting GPIO or peripheral functions using mux bits in a memory-mapped register block. It exposes fixed pin groups and functions, but it does not register a GPIO chip.

## Important APIs/Data Structures

- `struct loongson2_pinctrl` stores the device, pinctrl descriptor/device, OF node pointer, spinlock, and mapped register base.
- `struct loongson2_pmx_group` combines a `struct pingroup` with register offset and mux bit.
- `struct loongson2_pmx_func` maps a function name to its groups.
- `loongson2_pmx_groups` defines groups such as `sdio`, CAN, PWM, I2C, NAND, SATA LED, I2S, HDA, and a synthetic `gpio` function group.
- `loongson2_pctrl_ops` and `loongson2_pmx_ops` supply static group/function enumeration and mux programming.

## Control Flow

Probe allocates the private state, maps the first platform resource, initializes the lock, fills a `pinctrl_desc`, and registers the controller. Generic DT parsing is delegated to `pinconf_generic_dt_node_to_map_all()`, with maps freed by `pinctrl_utils_free_map()`. When pinmux selects a group, the driver reads the group's configured register, clears the bit for function selector `0` and sets the bit for nonzero selectors, then writes the value back under the spinlock.

## Dependencies

The driver depends on a platform MMIO resource, OF compatible `loongson,ls2k-pinctrl`, pinctrl core APIs, generic pinconf DT mapping, `pinctrl-utils`, and basic MMIO helpers. It uses `arch_initcall()` rather than the usual module platform registration path.

## Integration Points

Device tree consumers select named groups/functions through the registered pinctrl device. The driver registers with the platform bus using an OF match table and unregisters through `module_exit()`. GPIO integration is by muxing pins into GPIO mode only; actual GPIO operations must be provided by another controller.

## Risks

`loongson2_pmx_set_mux()` treats function selector `0` as GPIO and every other selector as the peripheral function for the selected group, so function/group mismatches are not validated beyond pinctrl core mapping. The `gpio_pins` table includes suspicious values such as `43` while the pin descriptor list skips some numbers, and contains `46` where `54` might be expected; because this report is bounded to the file, that should be verified against hardware data before edits. Group and function accessors do not range-check selectors.

## Test/Build Signals

Build signals include successful compilation with platform, OF, pinctrl, and MMIO support. Runtime signals include successful resource mapping, pinctrl registration, and correct bit changes in the mux register for each declared group. DT tests should verify all group/function names map, invalid combinations are rejected by pinctrl mapping where possible, and repeated mux changes remain atomic under the spinlock.
