# Research: sources/linux/drivers/gpio/gpio-mxc.c

## Purpose
This driver supports i.MX/MXC GPIO controllers including i.MX1, i.MX21, i.MX31, i.MX35, i.MX7D, and i.MX8 variants. It exposes 32-line GPIO banks, handles SoC-specific register layouts, cascaded interrupts, runtime PM, syscore suspend/resume, and i.MX SCU pad wakeup configuration.

## Important APIs/Data Structures
`struct mxc_gpio_hwdata` describes per-SoC register offsets and interrupt encoding values. `struct mxc_gpio_port` stores list linkage, base address, clocks, parent IRQs, IRQ handler choice, IRQ domain, generic GPIO chip, both-edge emulation mask, saved registers, wakeup state, per-pad IRQ type, and hardware data. A global `mxc_gpio_ports` list supports MX2 shared interrupt handling and syscore PM.

## Control Flow
`mxc_gpio_probe()` allocates a port, maps registers, obtains one or two parent IRQs, enables the optional clock, initializes runtime PM, disables and clears interrupts, selects MX2 shared or MX3 per-port chained handler, initializes a generic GPIO chip, registers it, creates a legacy IRQ domain, initializes a generic irq chip, links the port into the global list, and drops the runtime PM reference. IRQ type programming writes ICR/EDGE_SEL registers, handles both-edge either in hardware or by level-trigger polarity flipping, records pad type, and forces the GPIO to input. Chained handlers read masked status and dispatch child IRQs. Runtime suspend saves registers for power-off variants, disables the clock, and removes chained handlers; resume reverses that.

## Dependencies
The driver depends on OF matching, gpiolib generic MMIO, IRQ domains and generic irq chips, clocks, runtime PM, syscore ops, pinctrl generic config for selected i.MX8 wakeup pads, and platform IRQ resources.

## Integration Points
The driver is DT-only but preserves fixed sysfs bases when `CONFIG_GPIO_SYSFS` is enabled. `to_irq` maps through the per-bank IRQ domain. Wake-capable pads use `irq_set_wake` plus noirq suspend/resume to program SCU wakeup config via `gpiochip_generic_config()` on i.MX8DXL/QXP/QM.

## Risks
Both-edge emulation on older hardware flips level triggers and can race with line transitions. The global port list is used by interrupt and syscore paths, so lifetime assumptions matter because there is no visible remove path. i.MX8QM lacks falling-edge pad wake support and disables that wake mode with a warning. Runtime PM removes chained handlers while powered off; users must hold runtime references through request/free.

## Test/Build Signals
Build with OF, GPIO_GENERIC, IRQ domains, PM runtime, and target i.MX support. Runtime validation includes GPIO bank probe for each compatible, direction/value behavior, one-IRQ and two-IRQ parent configurations, MX2 shared IRQ dispatch, both-edge emulation, wakeup pad programming on i.MX8, runtime suspend/resume, and syscore suspend/resume state restoration.
