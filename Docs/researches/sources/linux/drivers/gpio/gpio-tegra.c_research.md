# Research: sources/linux/drivers/gpio/gpio-tegra.c

## Purpose
This is the GPIO controller driver for older NVIDIA Tegra SoCs such as Tegra20, Tegra30, and Tegra210. It provides banked MMIO GPIO control, pinctrl handoff, debounce support on Tegra210, chained IRQ handling, wake handling, debugfs state display, and suspend/resume save/restore.

## Important APIs/Data Structures
`struct tegra_gpio_bank` stores locks, debounce counts, and PM register snapshots per bank/port. `struct tegra_gpio_soc_config` captures SoC register layout and debounce capability. `struct tegra_gpio_info` stores device state, MMIO base, bank list, IRQ list, SoC config, and gpiochip. Register macros compute per-bank/per-port offsets.

## Control Flow
GPIO callbacks use masked write registers for configuration, output, interrupt enable, and debounce. Probe counts platform IRQs to determine bank count, initializes locks and IRQ parent lists, detects a PMC parent domain for hierarchical Tegra210-style IRQ routing, maps registers, disables all GPIO interrupts, registers the gpiochip, and creates debugfs output when enabled. IRQ type setup programs `GPIO_INT_LVL`, locks the line as IRQ, selects edge or level handlers, and optionally forwards type to a parent domain. The chained handler scans the bank associated with the parent IRQ and dispatches pending child IRQs.

## Dependencies
It depends on platform IRQ resources, OF matching, pinctrl GPIO APIs, gpiolib IRQ infrastructure, optional PMC irqdomain, debugfs, and system sleep PM.

## Integration Points
The driver binds to `nvidia,tegra20-gpio`, `nvidia,tegra30-gpio`, and `nvidia,tegra210-gpio`. Pinctrl request/free and direction calls are integrated into GPIO request and direction changes.

## Risks
The driver assumes one parent IRQ per bank. Debounce count is shared per port and only ever raised to the maximum requested value. `gc.base = 0` creates fixed global numbering, which may conflict with dynamic-numbering expectations in newer systems. Wake save/restore depends on per-bank cached `wake_enb`.

## Test/Build Signals
Build requires gpiolib, pinctrl, OF, and IRQ support. Runtime validation should cover all supported SoC register strides, hierarchical PMC-backed IRQs, debounce on Tegra210, debugfs register dumps, wake IRQs, and suspend/resume state preservation.
