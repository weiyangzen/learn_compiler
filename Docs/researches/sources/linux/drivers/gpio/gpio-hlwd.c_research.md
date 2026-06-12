# Research: sources/linux/drivers/gpio/gpio-hlwd.c

## Purpose
This driver supports the Nintendo Wii Hollywood GPIO block. It claims GPIO ownership, exposes up to 32 GPIO lines via gpiolib, and optionally provides interrupt-controller functionality for boards whose Device Tree marks the node as an interrupt controller.

## Important APIs/Data Structures
`struct hlwd_gpio` stores a `gpio_generic_chip`, MMIO register base, parent IRQ, and bitmaps for edge emulation. Register offsets distinguish Broadway-accessible `HW_GPIOB_*` registers from the full `HW_GPIO_*` space. Key APIs are `hlwd_gpio_irqhandler`, IRQ mask/unmask/enable/type callbacks, and `gpio_generic_chip_init`.

## Control Flow
Probe maps the MMIO resource, writes `HW_GPIO_OWNER` so lines are accessed via `HW_GPIOB_*`, initializes the generic chip in big-endian byte order, reads optional `ngpios`, masks and acknowledges all interrupts, then optionally configures a `gpio_irq_chip`. IRQ handling reads pending flags masked by `INTMASK`, performs software edge emulation by toggling the interrupt level register, acknowledges emulated edges, and dispatches matching child IRQs.

## Dependencies
The implementation depends on OF platform probing, `ioread32be`/`iowrite32be`, generic GPIO helpers, chained IRQ handling, and `seq_file` for IRQ chip printing.

## Integration Points
The OF compatible is `nintendo,hollywood-gpio`. It integrates with the gpiolib generic MMIO helper for data and direction, and with gpiolib irqchip support only when firmware advertises `interrupt-controller`.

## Risks
Claiming all lines through `HW_GPIO_OWNER` assumes AHBPROT/firewall access is available. Edge interrupts are emulated with level hardware, so missed or bouncing levels can affect edge fidelity. The driver must initialize ownership before generic chip setup because the helper reads hardware state during initialization.

## Test/Build Signals
Build signals are the platform driver, OF match table, and module metadata. Runtime validation should cover register endian behavior, default 32-line fallback, interrupt masking/acknowledgment, edge emulation for rising/falling/both, and operation when no interrupt-controller property is present.
