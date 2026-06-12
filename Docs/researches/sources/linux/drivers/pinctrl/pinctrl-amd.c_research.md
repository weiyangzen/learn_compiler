# Research: sources/linux/drivers/pinctrl/pinctrl-amd.c

## Purpose

`pinctrl-amd.c` implements the AMD GPIO/pinctrl driver for ACPI-described AMD GPIO controllers. It exposes GPIO operations, pin configuration, optional IOMUX pinmuxing, IRQ handling, wake support, and suspend/hibernate register preservation.

## Important APIs and Data Structures

- `struct amd_gpio` from `pinctrl-amd.h` holds the MMIO bases, `gpio_chip`, `pinctrl_dev`, group table, IRQ number, spinlock, and saved PM registers.
- GPIO callbacks implement direction, get/set, debounce, and debug display around one 32-bit register per pin.
- `amd_pinconf_ops` supports `PIN_CONFIG_INPUT_DEBOUNCE`, `PIN_CONFIG_BIAS_PULL_DOWN`, `PIN_CONFIG_BIAS_PULL_UP`, and `PIN_CONFIG_DRIVE_STRENGTH`.
- `amd_gpio_irqchip` implements mask/unmask, enable/disable, wake, EOI, type selection, and immutable gpiochip IRQ resource helpers.
- `amd_pmxops` maps generic `iomux_gpio_N` functions to `IMX_F*_GPION` groups when an `iomux` resource is present.
- `amd_pinctrl_desc` binds the pin, group, pinmux, and pinconf operations.

## Control Flow

Probe allocates `struct amd_gpio`, maps the GPIO resource, obtains the parent IRQ, initializes the GPIO chip callbacks, derives `ngpio` from resource size, loads the static KernCZ groups, optionally maps an IOMUX resource, registers the pinctrl device, clears wake bits, configures the gpiochip IRQ domain, adds the gpiochip and pin range, requests the shared parent IRQ, then registers ACPI wake and s2idle hooks.

GPIO operations read or modify `base + offset * 4` under `raw_spin_lock_irqsave()`. IRQ type configuration programs trigger and active-level bits, temporarily enables the interrupt while polling for hardware debounce/mask settling, then restores the intended register value. The parent IRQ handler reads wake status registers, scans status bits covering four pins each, dispatches active child IRQs, masks non-IRQ lines that caused status, and writes EOI.

Suspend/hibernate saves registers only for pins with mux owners, GPIO owners, or IRQ usage. It masks non-wake interrupts and clears debounce before sleep; resume merges pending wake/interrupt bits and restores saved registers.

## Dependencies

The driver depends on ACPI matching, platform resources, MMIO accessors, gpiolib, gpiochip IRQ infrastructure, pinctrl core utilities, pinconf generic definitions, interrupt handling, suspend/hibernate PM, and the static register/pin/group data in `pinctrl-amd.h`.

## Integration Points

It binds ACPI IDs `AMD0030`, `AMDI0030`, `AMDI0031`, and `AMDI0033`. It integrates with gpiolib as a GPIO provider, pinctrl as a controller, pinconf via `gpio_chip.set_config`, irqdomain through `gpio_chip.irq`, ACPI wake handling through `acpi_register_wakeup_handler()`, and LPS0/s2idle diagnostics through `acpi_register_lps0_dev()`.

## Risks

- `amd_pinctrl_desc` is static and `amd_get_iomux_res()` can set `desc->pmxops = NULL`; this global mutation affects all instances.
- IRQ type programming busy-waits with the raw spinlock held until hardware reports interrupt-enable set.
- Debugfs output uses non-ASCII glyphs, which can be awkward for log processing and terminals.
- The handler masks spurious active GPIOs, so misconfigured wake/IRQ lines may become disabled until reconfigured.
- PM save/restore is selective; pins not owned by kernel/userspace/IRQ are intentionally not restored.

## Test/Build Signals

Build coverage depends on `CONFIG_PINCTRL_AMD`, ACPI, GPIO, IRQ, and PM options. Runtime signals include successful ACPI probe, gpiochip registration, valid child IRQ delivery for edge/level triggers, wake from S0i3/S3/S4 cases, and preservation of active GPIO configurations across suspend/hibernate.
