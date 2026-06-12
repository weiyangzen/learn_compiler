# Research: sources/linux/arch/arm/mach-sa1100/include/mach/irqs.h

## Purpose
This header defines the canonical interrupt numbering for SA1100 core IRQs, GPIO IRQ fanout, board-reserved IRQ slots, and the derived `NR_IRQS` sizing rules. It is the bridge between SoC hardware interrupt sources and Linux IRQ domain sizing in legacy ARM code.

## Important APIs/Data Structures
Important definitions are the core `IRQ_*` numbers for peripheral blocks, `IRQ_GPIO0` through `IRQ_GPIO27`, the board extension window `IRQ_BOARD_START` to `IRQ_BOARD_END`, and `SA1100_NR_IRQS`. The `NR_IRQS_LOCOMO` conditional shows how non-sparse companion interrupts alter global sizing.

## Control Flow
There is no runtime flow, but the header drives control flow elsewhere by determining which IRQ numbers chained handlers and platform devices use. Preprocessor conditions decide whether LoCoMo extra IRQs must be counted into the fixed global IRQ space.

## Dependencies
The file depends on build configuration such as `CONFIG_SHARP_LOCOMO` and on the rest of the ARM IRQ subsystem respecting these fixed numbers. Consumers include board code, chained interrupt handlers, and peripheral drivers that request or advertise these IRQs.

## Integration Points
In this subset, `jornada720.c`, `neponset.c`, and `ssp.c` all use these numbers directly. Board headers such as `collie.h` also alias these generic IRQs into board-specific names.

## Risks
Legacy fixed numbering is brittle: changing one constant can break every board and chained handler that assumes stable offsets. The split between core GPIO service interrupts and per-GPIO logical IRQ numbers can also confuse readers and new code.

## Test/Build Signals
The build signal is broad compilation of board files and interrupt setup code. Runtime confidence comes from chained boards like Neponset dispatching the right child IRQs and from GPIO, UART, timer, and SSP interrupts landing on the expected handlers.
