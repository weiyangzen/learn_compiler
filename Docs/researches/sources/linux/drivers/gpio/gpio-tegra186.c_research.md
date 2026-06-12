# Research: sources/linux/drivers/gpio/gpio-tegra186.c

## Purpose
This driver supports newer NVIDIA Tegra GPIO controllers, including Tegra186, Tegra194, Tegra234, Tegra241, Tegra256, Tegra264, and Tegra410 ACPI variants. It handles port tables with non-uniform pin counts, secure/VM access filtering, hierarchical IRQ routing, optional hardware timestamping, and pinctrl range registration.

## Important APIs/Data Structures
`struct tegra_gpio_port` describes name, bank, port, and pin count. `struct tegra_gpio_soc` describes each SoC instance, port table, interrupt routing capacity, pin ranges, pinmux compatible, GTE support, and VM support. `struct tegra_gpio` embeds a gpiochip plus flexible parent IRQ storage. GPIO callbacks include get/set/direction, debounce config, OF xlate, and optional hardware timestamp enable/disable.

## Control Flow
Probe counts IRQs, allocates `struct tegra_gpio`, maps security and GPIO apertures, validates IRQs per bank, generates per-line names, installs gpiochip and irqchip callbacks, optionally programs default route mappings, attaches a wakeup parent domain, builds an IRQ parent map per GPIO, and registers the gpiochip. Logical GPIO offsets are translated through ordered port tables into register base addresses. IRQ handling scans ports belonging to the firing parent bank and dispatches status bits through the child domain.

## Dependencies
It depends on DT/ACPI matching, Tegra GPIO binding headers, gpiolib, hierarchical IRQ domains, platform resources, property APIs, pinctrl, and optional HTE timestamp support.

## Integration Points
The file is a central SoC data table and driver for multiple `nvidia,*-gpio*` compatibles plus ACPI IDs `NVDA0108` through `NVDA0808`. It can connect to PMC/wakeup parent domains and pinmux devices.

## Risks
The route-mapping initialization assumes Linux owns all pins when security registers are unlocked. Access filtering depends on secure/VM register readability and may hide GPIOs if firmware policies are unexpected. Multi-IRQ-per-bank hardware is simplified to one interrupt per bank for parents, limiting routing flexibility.

## Test/Build Signals
Build requires the referenced DT binding headers, gpiolib, IRQ hierarchy, and platform property support. Runtime tests should verify each SoC table's GPIO count, valid mask filtering, interrupt parent mapping, debounce limit handling, HTE callbacks on `has_gte` SoCs, OF xlate numbering, and ACPI match data.
