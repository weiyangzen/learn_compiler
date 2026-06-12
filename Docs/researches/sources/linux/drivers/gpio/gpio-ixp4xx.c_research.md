# Research: sources/linux/drivers/gpio/gpio-ixp4xx.c

## Purpose
This built-in platform driver supports Intel IXP4xx SoC GPIOs. It registers a 16-line gpiochip, configures optional GPIO14/GPIO15 clock outputs, and maps GPIO interrupts into the parent interrupt controller.

## Important APIs/Data Structures
`struct ixp4xx_gpio` contains a `gpio_generic_chip`, device pointer, MMIO base, and `irq_edge` bitmap. Register definitions cover data, output-enable, input, interrupt status/type, clock, and debounce select. Important routines are IRQ ack/mask/unmask/set_type, `ixp4xx_gpio_child_to_parent_hwirq`, and `ixp4xx_gpio_probe`.

## Control Flow
Probe maps the MMIO block, resolves the parent IRQ domain, programs clock-output muxing based on DT properties and machine quirks, initializes generic GPIO callbacks with endian-aware flags, assigns fixed base 0, configures hierarchical IRQ mapping for GPIO lines 0-12, and registers the gpiochip. IRQ type programming writes three-bit style fields in GPIT1/GPIT2 and forces interrupt lines to input.

## Dependencies
It depends on OF IRQ/domain APIs, generic GPIO helpers, raw MMIO access, machine compatibility checks, and irqchip hierarchy support.

## Integration Points
The OF compatible is `intel,ixp4xx-gpio`. The driver integrates with DT properties `intel,ixp4xx-gpio14-clkout` and `intel,ixp4xx-gpio15-clkout`, and with the CPU interrupt parent through `child_to_parent_hwirq`.

## Risks
Only GPIO lines 0-12 can map to dedicated parent IRQs; lines 13-15 return `-EINVAL` for IRQ mapping. The fixed gpiochip base is retained for legacy users. Big-endian operation requires the compile-time `CONFIG_CPU_BIG_ENDIAN` flag to select the correct generic GPIO byte-order mode.

## Test/Build Signals
Build signal is `builtin_platform_driver`, so it is linked into relevant kernels. Runtime tests should verify DT parent domain discovery, clock-output property programming, all supported IRQ trigger styles, parent IRQ mapping, and GPIO register endianness on little- and big-endian configurations.
