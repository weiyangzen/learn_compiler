# Research: sources/linux/drivers/pinctrl/pinctrl-keembay.c

## Purpose

This file implements the Intel Keem Bay SoC pinctrl, pinmux, pin configuration, GPIO, and GPIO interrupt driver. It exposes each GPIO-capable pad as a single-pin pinctrl group, builds function lists dynamically from the static pin table, and registers a `gpio_chip` backed by two MMIO regions.

## Important APIs/Data Structures

- `struct keembay_pinctrl` is the main driver state: pinctrl device, two MMIO bases, GPIO chip, SoC data, raw spinlock, dynamically built group/function counts, IRQ source state, and per-trigger capacity counters.
- `struct keembay_mux_desc` stores a mux mode and function name for each pin entry.
- `struct keembay_gpio_irq` tracks one of eight GPIO interrupt source lines, including parent IRQ line, shared pins, trigger type, and sharing count.
- `keembay_pinctrl_desc` wires generic pinctrl group ops, generic pinmux function ops, and custom generic pinconf get/set callbacks.
- `keembay_gpio_irqchip` supplies `irq_enable`, `irq_disable`, `irq_set_type`, and an empty `irq_ack` required by edge IRQ handling.

## Control Flow

Probe allocates `struct keembay_pinctrl`, maps two platform resources, initializes the raw spinlock, reads `ngpios`, registers the pinctrl device, builds one group per pin, builds unique functions from all pin mux descriptions, registers the GPIO chip, and stores driver data. Mux selection resolves the selected generic group and function, reads the target pin's mode register, replaces the mux select field, and writes it back. Pinconf get/set reads or updates pull, Schmitt, slew, and drive-strength bits in each pin's mode register. GPIO direction and value paths use mode bits plus data input/output/high/low registers. IRQ enable finds a compatible parent interrupt source and free slot, optionally inverts the pin for low/falling semantics, then writes the pin number plus enable bit into the source configuration register. The chained parent handler scans enabled 8-bit clumps and dispatches mapped child IRQs when the corresponding input is active.

## Dependencies

The driver depends on platform MMIO resources, an OF match for `intel,keembay-pinctrl`, `ngpios` in firmware, optional parent IRQ resources, pinctrl core helpers, pinmux generic helpers, pinconf generic parsing, gpiolib, and IRQ core helpers. It includes local pinctrl internals `core.h` and `pinmux.h`.

## Integration Points

The OF-compatible platform driver registers via `module_platform_driver`. Device tree consumers interact through generic pinctrl maps and GPIO ranges added with `gpiochip_add_pin_range`. GPIO consumers use the registered `gpio_chip`; IRQ consumers use the GPIO IRQ domain configured through `gpio_irq_chip`. Parent IRQ trigger types discovered from platform IRQ resources determine level/edge source capacity.

## Risks

`keembay_gpio_restore_default()` clears inversion with `val &= FIELD_PREP(..., 0)`, which evaluates to clearing nearly all bits rather than just the inversion field; any changes here need close review against hardware expectations. IRQ source allocation silently returns from `irq_enable` if no source or slot is available, so failures may be hard to diagnose. Low-level and falling-edge support is emulated through input inversion, which couples interrupt type changes to pad mode state. Function building assumes mux names with the same string always use the same mode value, so inconsistent table entries would register one mode for all matching groups.

## Test/Build Signals

Build coverage comes from compiling this platform driver with pinctrl, gpiolib, OF, and IRQ support. Runtime signals include successful mapping of both resources, successful `ngpios` parsing, pinctrl registration, group/function creation, GPIO chip registration, and correct parent IRQ discovery. Useful hardware tests include DT pinmux selection, GPIO input/output direction and value reads, pull/drive/slew/Schmitt pinconf round trips, and edge/level GPIO IRQ dispatch across all eight parent sources.
