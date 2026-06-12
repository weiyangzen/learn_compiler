# Research: sources/linux/drivers/gpio/gpio-vf610.c

## Purpose
This driver supports Freescale/NXP VF610, i.MX7ULP, and i.MX8ULP-style GPIO controllers that combine PORT interrupt configuration registers with GPIO data/direction registers.

## Important APIs/Data Structures
`struct fsl_gpio_soc_data` captures whether a SoC has a PDDR direction register and whether PORT/GPIO resources are separate. `struct vf610_gpio_port` embeds a generic gpio chip, PORT and GPIO bases, IRQ type cache per pin, optional clocks, and parent IRQ.

## Control Flow
Probe selects SoC data, handles legacy compatible combinations for dual-base layout, maps resources, gets the parent IRQ, enables optional `port` and `gpio` clocks with devm cleanup, initializes a generic GPIO chip with pinctrl backend flags, masks all pin interrupts, clears ISFR, configures a gpio irqchip with a single parent IRQ, and registers the gpiochip. IRQ set-type stores PORT IRQC encoding and chooses edge or level handlers. Unmask writes the cached IRQC into each pin PCR; mask clears PCR. The chained handler reads ISFR, clears each pending bit, and dispatches child IRQs.

## Dependencies
It depends on OF match data, platform MMIO/IRQ resources, optional clocks, `gpio-generic`, pinctrl backend integration, and gpiolib IRQ helpers.

## Integration Points
Compatibles include `fsl,vf610-gpio`, `fsl,imx7ulp-gpio`, and `fsl,imx8ulp-gpio`, with special handling for combined compatible strings such as i.MX93/i.MX8ULP legacy layouts.

## Risks
Masking an IRQ writes zero to the whole PCR, potentially clearing mux or pull configuration if those bits are not managed elsewhere. Clock resources are optional except for deferred probes, so missing non-deferred clocks are tolerated. Direction support depends on `have_paddr`; VF610 lacks direction register wiring in the generic config.

## Test/Build Signals
Build requires gpio-generic, pinctrl, clock, and IRQ support. Runtime validation should cover dual-base and single-resource layouts, optional clock behavior, all IRQ trigger encodings, wake enable/disable, and pinctrl-backed GPIO requests.
