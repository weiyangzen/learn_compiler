# Research: sources/linux/drivers/gpio/gpio-mxs.c

## Purpose
This driver supports Freescale MXS GPIO controllers on i.MX23 and i.MX28. It exposes each 32-line bank through gpiolib, uses shared pinctrl register space, and implements cascaded GPIO interrupts with both-edge emulation.

## Important APIs/Data Structures
`struct mxs_gpio_port` stores shared MMIO base, bank ID, parent IRQ, IRQ domain, generic GPIO chip, device pointer, SoC ID, and both-edge mask. Register macros compute bank-specific offsets for DOUT, DIN, DOE, IRQ routing, enable, level, polarity, and status, with different base offsets for i.MX23 versus i.MX28.

## Control Flow
`mxs_gpio_probe()` obtains the `gpio` alias ID, SoC match data, and parent IRQ, maps the parent pinctrl MMIO region once into a static base, disables and clears interrupts for the bank, allocates legacy IRQ descriptors/domain, initializes a two-type generic irq chip, installs the chained parent handler, initializes a generic GPIO chip with set/clear and direction registers, and registers it with a fixed base of `id * 32`. IRQ type setup chooses level/polarity bits, uses alternate generic irq chip types for level versus edge, and configures both-edge by choosing the opposite edge from current input state. The chained handler acks the parent, reads enabled pending bits, flips polarity for both-edge pins, and dispatches child IRQs.

## Dependencies
The driver depends on OF matching for `fsl,imx23-gpio` and `fsl,imx28-gpio`, parent pinctrl MMIO mapping through OF, gpiolib generic MMIO, IRQ domains/generic chips, and platform IRQ resources. It registers at `postcore_initcall()`.

## Integration Points
All banks share one statically mapped pinctrl register region from the parent node. `to_irq` returns mappings from the per-bank legacy IRQ domain. Wake support maps child IRQ wake enable to the bank parent IRQ.

## Risks
The static shared MMIO base is unmapped in error paths even though other banks may share it, which is fragile during partial probe failure. There is no remove path for registered gpiochips or chained handlers. Both-edge support is polarity flipping and can miss rapid transitions. Fixed bases preserve legacy numbering but are less flexible than dynamic allocation.

## Test/Build Signals
Build with MXS/i.MX platform support, OF, GPIO_GENERIC, and IRQ domains. Runtime validation includes probing all banks, correct i.MX23 versus i.MX28 register offsets, GPIO direction/value behavior, child IRQ delivery for edge and level modes, both-edge emulation, and wake enable/disable on the parent IRQ.
