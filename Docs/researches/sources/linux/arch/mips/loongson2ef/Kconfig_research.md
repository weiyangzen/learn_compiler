# Research: sources/linux/arch/mips/loongson2ef/Kconfig

## Purpose
- Defines machine-type and southbridge/timer options for the Loongson 2E/2F family.

## Important APIs/Data Structures
- Primary symbols are `LEMOTE_FULOONG2E`, `LEMOTE_MACH2F`, `CS5536`, `CS5536_MFGPT`, `LOONGSON_UART_BASE`, and `LOONGSON_MC146818`.
- The file also carries large `select` sets that describe CPU, PCI, ISA, timer, endian, and early-printk capabilities for each machine family.

## Control Flow
- Inside `MACH_LOONGSON2EF`, the machine-type choice selects either the 2E mini-PC or the broader 2F family and pulls in the correct capability set.
- Additional bools then gate CS5536 support, the MFGPT timer, UART base support, and the RTC path.

## Dependencies
- Depends on `MACH_LOONGSON2EF` and generic timer/high-resolution timer config.
- Its symbols drive the sibling Makefiles and CS5536 support subtree.

## Integration Points
- This file turns board-family policy into concrete build choices for the Loongson common code and southbridge virtualization support.

## Risks
- A wrong machine-family selection changes fundamental CPU/board assumptions such as timer source, early console support, and southbridge type.

## Test/Build Signals
- The resolved `CONFIG_*` symbols and resulting object graph are the build signals.
- Correct board boot, timer behavior, and CS5536 availability validate the selection at runtime.
