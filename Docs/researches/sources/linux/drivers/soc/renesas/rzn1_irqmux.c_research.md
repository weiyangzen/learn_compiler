# Research: sources/linux/drivers/soc/renesas/rzn1_irqmux.c

## Purpose
Configures the Renesas RZ/N1 GPIO interrupt multiplexer by translating DT `interrupt-map` entries into mux register writes that route GPIO interrupt sources to fixed GIC SPI output lines.

## Important APIs/Data Structures
- `RZN1_IRQMUX_GIC_SPI_BASE` is 103 and `RZN1_IRQMUX_NUM_OUTPUTS` is 8.
- `rzn1_irqmux_parent_args_to_line_index()` validates parent interrupt specifiers and converts GIC SPI numbers to mux output indices.
- `rzn1_irqmux_probe()` maps registers, validates interrupt/address cell properties, parses the interrupt-map, and writes each child source hwirq to the selected output register.

## Control Flow
Probe maps the MMIO resource, checks that `#interrupt-cells = <1>` and `#address-cells = <0>`, initializes an OF interrupt-map parser, then iterates each item. For every map item it validates the parent GIC args, rejects duplicate output-line definitions with a bitmap, and writes the child interrupt number into `regs[index]`.

## Dependencies
Uses platform MMIO mapping, OF interrupt-map parser APIs, GIC DT binding constants, bitmap helpers, and platform-driver infrastructure.

## Integration Points
- OF compatible: `renesas,rzn1-gpioirqmux`.
- The DT `interrupt-map` is the primary configuration interface.
- The parent interrupt controller is expected to be GIC with three-cell SPI specifiers.

## Risks
Only GIC SPI lines 103 through 110 are accepted; board DT mistakes fail probe. Duplicate parent outputs are rejected to avoid ambiguous mux programming. The code writes registers as `u32 __iomem *regs` plus index, relying on 32-bit register spacing.

## Test/Build Signals
Build with `CONFIG_RZN1_IRQMUX`. Runtime validation is successful probe on valid DT, register programming for each interrupt-map item, and GPIO interrupts arriving at the expected GIC lines.
