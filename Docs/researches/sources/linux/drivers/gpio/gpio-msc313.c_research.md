# Research: sources/linux/drivers/gpio/gpio-msc313.c

## Purpose
This built-in platform driver exposes GPIO pads on MStar/SigmaStar MSC313 and SSD20xD-family SoCs. It maps sparse pad control registers into a dense gpiolib namespace and delegates supported interrupts to the parent GIC domain.

## Important APIs/Data Structures
`struct msc313_gpio_data` stores SoC-specific line names, register offsets, and line count. `struct msc313_gpio` stores the MMIO base, selected data table, and suspend save buffer. Large static name/offset tables describe functional pads such as FUART, SR, SD, I2C1, SPI0, UART, TTL, and GPIO pads. `msc313_gpio_irqchip` is a hierarchical irqchip forwarding most operations to the parent.

## Control Flow
`msc313_gpio_probe()` gets OF match data, finds the parent interrupt domain, allocates state and save storage, maps registers, allocates a gpiochip, installs GPIO callbacks and line names, configures hierarchical IRQ translation, and registers the chip. GPIO get/set/direction operations read or write one byte at the pad-specific offset using `MSC313_GPIO_IN`, `MSC313_GPIO_OUT`, and `MSC313_GPIO_OEN`. Child-to-parent IRQ mapping only accepts SPI0 pad offsets and maps them to GIC SPI parent hwirqs 28-31. Suspend saves output and output-enable bits for every line; resume writes saved bits back.

## Dependencies
The driver depends on OF, a parent IRQ domain, dt-bindings for MSC313 GPIO and ARM GIC cells, gpiolib, and architecture configuration for the SoC tables under `CONFIG_MACH_INFINITY`.

## Integration Points
OF compatibles `mstar,msc313-gpio` and `sstar,ssd20xd-gpio` select the pad map when compiled. The hierarchical IRQ setup uses a custom parent fwspec that forces `GIC_SPI` as the first cell. GPIO request/free delegates to generic pinctrl-aware gpiolib helpers.

## Risks
Only SPI0 lines expose interrupts; `child_to_parent_hwirq` returns `-EINVAL` for all other pads. Resume writes only saved OUT/OEN bits, not full register state, which is intentional but can clear unrelated bits if the hardware expects preserved fields. The driver allocates the gpiochip separately from private state, so future edits must keep lifetime tied to devm registration. `get` returns the raw input bit value, not normalized with `!!`.

## Test/Build Signals
Build with the relevant SoC config and gpiolib. Runtime validation includes correct line names/count per compatible, byte-level direction/value changes at sparse offsets, hierarchical IRQ mapping for SPI0 pads only, and suspend/resume restoring output and enable state.
