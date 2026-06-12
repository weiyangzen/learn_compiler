# Research: sources/linux/drivers/gpio/gpio-mpc5200.c

## Purpose
This driver supports Freescale MPC52xx GPIO blocks. It registers separate platform drivers for the 8-line wakeup GPIO block and the 32-line simple GPIO block.

## Important APIs/Data Structures
`struct mpc52xx_gpiochip` stores a gpiochip, mapped registers, and shadow copies of data output, GPIO enable, and direction registers. A global spinlock serializes register read-modify-write operations across both blocks. The driver uses MPC52xx register structures from architecture headers.

## Control Flow
For wakeup GPIOs, callbacks map GPIO offsets to reverse bit positions in 8-bit registers and operate on `wkup_ival`, `wkup_dvo`, `wkup_ddr`, and `wkup_gpioe`. For simple GPIOs, callbacks map offsets to reverse bit positions in 32-bit big-endian registers and operate on `simple_ival`, `simple_dvo`, `simple_ddr`, and `simple_gpioe`. Each probe allocates state, configures callbacks, labels the chip by OF node, maps the resource, registers the chip, and captures initial shadow register values. Module init registers both platform drivers at `subsys_initcall()`.

## Dependencies
The driver depends on OF platform devices, PowerPC MPC52xx architecture register definitions, `in_8/out_8`, `in_be32/out_be32`, and gpiolib. It matches `fsl,mpc5200-gpio-wkup` and `fsl,mpc5200-gpio`.

## Integration Points
Wakeup and simple GPIO controllers appear as separate dynamic-base gpiochips. The driver deliberately initializes early so board/platform users can acquire GPIOs during later subsystem init.

## Risks
The driver uses software shadows for output, direction, and enable registers, so any external register modification after probe can be overwritten by later GPIO operations. GPIO numbering follows hardware bit numbering with reversed bit positions, which is easy to misuse when mapping board signals. There is no IRQ support in this file despite the wakeup block name.

## Test/Build Signals
Build on MPC52xx-capable PowerPC configurations with OF and gpiolib. Runtime validation includes both compatible nodes probing, correct initial shadow capture, direction/value toggling on wakeup and simple banks, and no lost register state when multiple lines are updated under the shared spinlock.
