# Research: sources/linux/drivers/pinctrl/intel/pinctrl-cherryview.c

## Purpose
This file implements the Intel Cherryview/Braswell pinctrl and GPIO driver. It contains local handling for Cherryview pad registers, pinmux, pinconf, GPIO, IRQ routing, ACPI MMIO opregion access, DMI quirks, and noirq suspend/resume.

## Important APIs/Data Structures
Register macros cover community interrupt registers and per-pad `CHV_PADCTRL0/1` fields. `struct intel_pad_context` saves padctrl state, and `struct intel_community_context` stores interrupt line mappings and saved interrupt mask state. The file defines SoC data for southwest, north, east, and southeast communities. Operation tables include `chv_pinctrl_ops`, `chv_pinmux_ops`, `chv_pinconf_ops`, `chv_gpio_chip`, `chv_gpio_irq_chip`, and `chv_pinctrl_pm_ops`.

## Control Flow
`subsys_initcall(chv_pinctrl_init)` registers the platform driver for ACPI ID `INT33FF`. Probe selects SoC data, maps one MMIO resource, derives pad register base, initializes interrupt-line context, registers pinctrl, registers gpiochip/IRQ handling, and installs an ACPI address-space handler. Pinmux refuses locked pads, writes mode and output-enable inversion fields, and exits GPIO mode. GPIO request switches unlocked pads into GPIO mode and clears triggering. Pinconf supports bias, high-impedance query, push-pull, and open-drain. IRQ setup maps pins to scarce interrupt lines, works around BIOS line conflicts, and dispatches pending `CHV_INTSTAT` bits.

## Dependencies
The file depends on `pinctrl-intel.h`, ACPI, DMI, gpiolib, irqdomain/chained IRQ infrastructure, pinctrl/pinmux/generic pinconf, PM, raw spinlocks, and MMIO helpers.

## Integration Points
ACPI ID `INT33FF` binds Cherryview/Braswell firmware devices. The ACPI address-space handler exposes controller MMIO access to ACPI methods. DMI entries disable the usual IRQ valid-mask behavior for known Chromebook platforms with hardcoded IRQ assumptions.

## Risks
Locked pads limit what Linux can change and cause `-EBUSY` paths. Interrupt-line allocation is constrained and can conflict with BIOS mappings. Some DMI-quirked systems need nonstandard irqdomain numbering. Suspend/resume must skip locked pads and restore interrupt masks in the correct order. The write-then-readback pattern is intentional for bus completion.

## Test/Build Signals
Build signal is `CONFIG_PINCTRL_CHERRYVIEW` with `PINCTRL_INTEL` namespace import. Runtime signals include successful `INT33FF` probe, installed ACPI handler, registered gpiochip, no unmapped interrupt-line warnings, correct DMI quirk behavior on listed systems, and stable pad state across suspend/resume.
