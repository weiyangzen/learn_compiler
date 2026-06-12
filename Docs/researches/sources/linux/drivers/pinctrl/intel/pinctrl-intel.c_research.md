# Research: sources/linux/drivers/pinctrl/intel/pinctrl-intel.c

## Purpose

This is the shared Intel pinctrl/GPIO core for modern Intel GPIO controllers. SoC-specific files supply `intel_pinctrl_soc_data`; this file maps resources, registers the pinctrl and GPIO devices, implements mux/config operations, handles GPIO IRQs, discovers hardware capabilities, and saves/restores selected pad state across system sleep.

## Important APIs/Data Structures

- Register macros cover global community registers (`REVID`, `CAPLIST`, `PADBAR`), pad ownership/locking, `PADCFG0/1/2`, GPIO routing, pull strengths, debounce, and interrupt configuration.
- `struct intel_pad_context` and `struct intel_community_context` store suspend/resume state.
- `intel_get_community()` maps a pin number to its community and is exported in namespace `PINCTRL_INTEL`.
- Pinctrl operations are implemented through `intel_pinctrl_ops`, pinmux through `intel_pinmux_ops`, and pinconf through `intel_pinconf_ops`.
- GPIO operations are exposed through `intel_gpio_chip`; IRQ operations use `intel_gpio_irq_chip`.
- Probe entry points are `intel_pinctrl_probe()`, `intel_pinctrl_probe_by_hid()`, `intel_pinctrl_probe_by_uid()`, and `intel_pinctrl_get_soc_data()`.
- PM integration exports `intel_pinctrl_pm_ops`.

## Control Flow

`intel_pinctrl_probe()` allocates `struct intel_pinctrl`, copies community templates, maps each community BAR, reads revision/capability data, locates pad configuration registers via `PADBAR`, builds pad groups from explicit GPPs or fixed group sizes, optionally probes an LPSS PWM block, gets the platform IRQ, initializes PM context, registers pinctrl, registers the GPIO chip, and stores driver data.

Pinmux requests check host ownership and lock state before writing PADCFG0 PMODE. GPIO requests set GPIO mode only when needed, preserving firmware settings if already configured. GPIO IRQ setup masks and clears interrupts, configures PADCFG0 event type/inversion, and dispatches pending enabled bits through the gpiochip IRQ domain.

Suspend saves pad configuration only for pads in active kernel/userspace use or direct-IRQ mode, plus interrupt masks and HOSTSW_OWN state. Resume masks all interrupts, restores saved pad configuration, masks, and host ownership for requested GPIOs.

## Dependencies

The core depends on Linux pinctrl, pinmux, pinconf, gpiolib, irqchip, ACPI, platform resources, PM, and optional `PWM_LPSS`. It includes `../core.h` and `pinctrl-intel.h`.

## Integration Points

All listed Intel descriptor drivers integrate here through `intel_pinctrl_soc_data`. ACPI/platform match data selects a descriptor, while gpiolib consumers use pin ranges generated from `intel_padgroup`. Pinconf uses generic pin config parameters for pull-up/down, high impedance, and debounce. IRQ consumers use the GPIO irqchip domain.

## Risks

The core is register-sensitive and shared across many SoCs. Incorrect community metadata can make padcfg addressing, ownership checks, GPIO offsets, or IRQ status bits wrong. Lock/ownership checks intentionally block writes, so firmware-owned pads may return `-EBUSY` or `-ENOTSUPP`. Capability discovery uses revision and capability list fields; uninitialized capability offsets or unusual hardware revisions can affect debounce, 1K pull-down, 3-bit ownership, and PWM probing. Suspend/resume intentionally avoids restoring unused pads, which protects firmware-owned pins but leaves behavior dependent on correct ownership/request tracking.

## Test/Build Signals

Build should cover namespace exports, optional `CONFIG_PWM_LPSS`, `CONFIG_PM_SLEEP`, and all SoC descriptor users. Runtime tests should verify probe on at least one explicit-GPP SoC and one fixed-size-GPP SoC, GPIO get/set/direction, pinmux mode changes, pinconf pull/debounce operations, IRQ edge/level handling, wake enable, and suspend/resume restoration of active GPIO and direct IRQ pads.
