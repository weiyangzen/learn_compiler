# Research: sources/linux/arch/powerpc/sysdev/ge/ge_pic.h

## Purpose
Declares the GE FPGA PIC entry points shared with board/platform code.

## Important APIs/Data Structures
Exports `gef_pic_get_irq()` for retrieving the active cascaded child interrupt and `gef_pic_init(struct device_node *)` for one-time controller setup. No data structures are defined here.

## Control Flow
The header contains no runtime logic. It simply exposes the functions implemented in `ge_pic.c`.

## Dependencies
Depends on the definition of `struct device_node` through include ordering in callers.

## Integration Points
Board setup code includes this header to initialize the GE FPGA PIC and, if needed, to query the active child IRQ from custom interrupt paths.

## Risks
The interface is intentionally tiny, so risk mainly comes from callers needing to know the initialization order and DT node ownership rules externally.

## Test/Build Signals
Build success confirms the declarations match `ge_pic.c`. There are no self-tests or additional generated artifacts here.
