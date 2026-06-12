# Research: sources/linux/drivers/pinctrl/intel/pinctrl-baytrail.c

## Purpose
This file implements the Intel Bay Trail GPIO/pinctrl driver. Unlike newer Intel table drivers, it contains local pinctrl, pinmux, pinconf, GPIO, IRQ, ACPI probing, and suspend/resume logic for SCORE, SUS, and NCORE GPIO communities.

## Important APIs/Data Structures
Register definitions cover `BYT_CONF0_REG`, `BYT_VAL_REG`, interrupt status, direct IRQ, and debounce registers. `struct intel_pad_context` stores suspend state. The file defines pin tables, pad maps, groups, functions, padgroups, communities, and `intel_pinctrl_soc_data` for SCORE, SUS, and NCORE. Operation tables include `byt_pinctrl_ops`, `byt_pinmux_ops`, `byt_pinconf_ops`, `byt_gpio_chip`, and `byt_gpio_irq_chip`.

## Control Flow
`subsys_initcall(byt_gpio_init)` registers the `byt_gpio` platform driver. Probe resolves ACPI SoC data, maps MMIO into duplicated community descriptors, registers pinctrl, then registers a gpiochip and optional chained IRQ handler. Pinmux writes `BYT_PIN_MUX` bits, with special GPIO mux values for selected SCORE and SUS pins. Pinconf handles bias disable/up/down and input debounce. GPIO paths read/write `BYT_VAL_REG`, and IRQ paths configure trigger bits in `BYT_CONF0_REG`, dispatch pending bits from `BYT_INT_STAT_REG`, and validate direct IRQ firmware setup. PM saves/restores selected CONF0 and VAL bits.

## Dependencies
The file depends on `pinctrl-intel.h`, pinctrl/pinmux/generic pinconf, gpiolib, interrupt core, ACPI, platform resources, PM, raw spinlocks, and MMIO helpers.

## Integration Points
ACPI IDs `INT33B2` and `INT33FC` bind to Bay Trail SoC data. The generic Intel helper functions provide group/function lookup and GPIO pin ranges, but this driver owns low-level register programming. GPIO consumers, pinctrl clients, and irqdomain users all enter through the registered gpiochip and pinctrl device.

## Risks
Firmware quirks are central: the driver forcibly reconfigures GPIO muxes and warns with `FW_BUG`. Direct IRQ mode can conflict with normal GPIO IRQ handling and is explicitly sanity-checked. Direction output must be a single register write to avoid known behavior issues. Suspend/resume only restores masked fields, so unrelated firmware changes outside those masks remain. Pad maps must match hardware register order.

## Test/Build Signals
Build coverage comes from `CONFIG_PINCTRL_BAYTRAIL`. Runtime signals include successful ACPI probe, registered gpiochip, no interrupt status errors during IRQ init, meaningful debugfs GPIO output, working bias/debounce pinconf, and correct restore logs across suspend/resume.
