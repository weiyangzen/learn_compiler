# Research: sources/linux/arch/arm/mach-sa1100/neponset.c

## Purpose
This file is the platform driver for the Neponset Assabet daughterboard. It detects the daughterboard, exposes its control registers as GPIO chips, creates child devices for SA1111 and SMC91x, installs a chained interrupt handler, and exports NCR control helpers to the rest of the board code.

## Important APIs/Data Structures
Important pieces are `struct neponset_drvdata`, the lookup tables for UART modem-control and PCMCIA GPIO wiring, `neponset_ncr_frob()`, the chained `neponset_irq_handler()`, `neponset_init_gpio()`, and probe/remove/resume methods. It also creates board-local IRQs starting at `IRQ_BOARD_START` and models several control/status registers as `gpio_reg` chips.

## Control Flow
Probe validates resources, ioremaps the register block, checks the `WHOAMI` ID, allocates child IRQ descriptors, wires the parent GPIO IRQ as a chained handler, creates four GPIO chips, installs GPIO lookup tables, disables conflicting Assabet GPIO drivers through NCR, and registers child `sa1111` and `smc91x` platform devices. The chained IRQ handler repeatedly reads IRR, acknowledges the parent IRQ, masks it when necessary for level-sensitive child sources, and dispatches synthetic child IRQs until the board-level causes clear.

## Dependencies
The driver depends on Assabet base-board concepts, SA1111 platform data, SMC91x platform registration, `gpio-reg`, gpiod lookup tables, IRQ descriptor management, and fixed memory windows for the daughterboard peripherals. It also expects only one active Neponset instance via the global `nep` pointer.

## Integration Points
Within this subset it is the implementation behind `mach/neponset.h` helpers and the main consumer of Assabet board data from `assabet.h`. It integrates serial modem-control GPIOs, PCMCIA GPIO wiring, the SA1111 companion chip, and the Ethernet MAC into the broader platform.

## Risks
The IRQ path is subtle because Ethernet and USAR lines are level-based but lack individual masks, forcing parent masking and repeated IRR polling. The global singleton model and direct child-device creation also make the driver fragile if resource descriptions or board assumptions change.

## Test/Build Signals
Build signals include successful resolution of GPIO, IRQ, SA1111, and SMC91x interfaces. Runtime validation means the driver reports the correct `WHOAMI`, child devices probe, modem-control GPIOs appear, and chained IRQs do not storm or wedge the parent line.
