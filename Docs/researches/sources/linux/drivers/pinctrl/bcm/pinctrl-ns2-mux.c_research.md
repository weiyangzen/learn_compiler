# Research: sources/linux/drivers/pinctrl/bcm/pinctrl-ns2-mux.c

## Purpose
This file implements the Broadcom Northstar2 group-based IOMUX pinctrl driver. It exposes mux groups for NAND, NOR, GPIO, PCIe wake/clock, UART, and PWM functions, and also implements per-pin generic pin configuration for the subset of pins with configuration registers. PWM routing is explicitly tied to selecting the related MFIO group as GPIO.

## Important APIs/Data Structures
`struct ns2_mux`, `struct ns2_pin_group`, and `struct ns2_pin_function` describe register base/offset/shift/mask/alt values, group pin lists, and function-to-group mappings. `struct ns2_pinconf` stores per-pin input-enable, pull, slew, and drive-strength bit locations. `struct ns2_pinctrl` owns the three MMIO regions, group/function tables, `mux_log`, and spinlock. The exported kernel integration is through `pinctrl_ops`, `pinmux_ops`, `pinconf_ops`, `pinctrl_desc`, an OF match for `brcm,ns2-pinmux`, and an `arch_initcall` platform-driver registration.

## Control Flow
Probe allocates `ns2_pinctrl`, maps three memory resources, initializes mux-log entries for the main and auxiliary mux registers, builds `pinctrl_pin_desc` records with `drv_data` pointing at `ns2_pins`, and registers the pinctrl device. Group/function callbacks return static table data. `ns2_pinmux_enable()` validates selectors, then `ns2_pinmux_set()` rejects conflicting double configuration before updating the selected mux register under the spinlock. Pinconf get/set unpack generic pinconf parameters and dispatch to helpers for bias, drive strength, slew rate, and input enable.

## Dependencies
The driver depends on Linux pinctrl core, generic pinconf packing, platform MMIO helpers, OF matching, and raw register access via `readl()`/`writel()`. It also includes pinctrl internal helpers from `../core.h` and `../pinctrl-utils.h`. It is not self-contained; it expects a device-tree node with three resources matching the mux and pinconf bases.

## Integration Points
Device-tree consumers select named functions and groups exposed by `ns2_pin_functions` and `ns2_pin_groups`. The pinctrl subsystem calls the mux and config callbacks during state application. The initcall registers the driver early enough for board pin states used by other devices.

## Risks
The mux-log is a software guard against conflicting register programming; stale or incomplete table entries can falsely allow or reject state combinations. Pins with `pin_conf.base == -1` deliberately reject pinconf, so broad pinconf states can fail if they include unsupported pins. The input-enable helper has inverted hardware semantics, which is easy to misread when changing `ns2_pin_set_enable()` or `ns2_pin_get_enable()`. Drive strength accepts only even values from 2 mA through 16 mA.

## Test/Build Signals
A compile build with the Broadcom pinctrl option covering this file should catch table/type drift. Runtime signals are successful probe of `brcm,ns2-pinmux`, absence of "double configuration error detected!" messages, valid debugfs pin/function listings, and successful application of pinctrl states that include mux plus supported pinconf properties.
