# Research: sources/linux/drivers/staging/media/atomisp/pci/system_local.c

## Purpose
This file provides the concrete AtomISP register base-address map for hardware blocks declared in `system_global.h` and `system_local.h`.

## Important APIs/Data Structures
It defines `const hrt_address` arrays for ISP control/DMEM/BAMEM, SP control/DMEM, MMU, DMA, ISYS2401 DMA, IRQ, GDC, FIFO monitor, GP device, GPIO, timed controller, input formatter, input system, RX, IBUF controllers, ISYS IRQ controllers, CSI frontend/backend controllers, pixel generators, and Stream2MMIO controllers. `GP_TIMER_BASE` is a scalar because timer registers are interleaved.

## Control Flow
There is no executable logic. Device accessors index these arrays by hardware ID to calculate register or memory addresses.

## Dependencies
It includes `system_local.h`, which supplies the ID counts and `hrt_address` type through global system definitions.

## Integration Points
All low-level AtomISP register access paths rely on this file for the physical/local address map. It is the data backing the extern declarations used by device-specific headers and helpers.

## Risks
Any wrong base address directs reads/writes to the wrong hardware block. Several ISP2401 input-system blocks are arranged by port A/B/C, so index ordering must match ID enums. Some legacy/commented alternatives show the map has hardware-generation nuance.

## Test and Build Signals
Build signals are array sizes matching enum counts. Runtime signals include successful SP/ISP/MMU/DMA setup, correct CSI port programming, and no register timeout caused by writing the wrong block.
