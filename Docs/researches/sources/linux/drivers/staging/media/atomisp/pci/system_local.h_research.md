# Research: sources/linux/drivers/staging/media/atomisp/pci/system_local.h

## Purpose
This header declares the local AtomISP hardware address map arrays used by low-level host access code.

## Important APIs/Data Structures
It conditionally enables virtual addresses for custom host builds, includes global system IDs, defines `GP_FIFO_BASE`, and declares extern base arrays for ISP, SP, MMU, DMA, IRQ, GDC, FIFO monitor, GP device/timer, GPIO, timed controller, input formatter, input system, RX, IBUF, ISYS IRQ, CSI frontend/backend, pixel generator, and Stream2MMIO.

## Control Flow
There is no executable flow. Callers include the header and index the extern arrays by IDs from `system_global.h`.

## Dependencies
It depends on `system_global.h` and legacy `hive_types.h` for `hrt_address`.

## Integration Points
`system_local.c` defines the declared arrays. Hardware access modules include this header to translate logical device IDs into addresses before register reads/writes.

## Risks
The header exposes raw address arrays without bounds checking. Callers must use valid IDs and appropriate hardware-generation paths. `GP_FIFO_BASE` is explicitly not a normal base address, so treating it like one would be hazardous.

## Test and Build Signals
Build signals include extern declarations matching definitions. Runtime signals include valid register access across AtomISP hardware blocks and no invalid address use during input-system or SP/ISP initialization.
