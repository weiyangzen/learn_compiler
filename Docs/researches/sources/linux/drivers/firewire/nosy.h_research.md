# Research: sources/linux/drivers/firewire/nosy.h

## Purpose
This header contains PCILynx register, interrupt, DMA, PCL command, FIFO, GPIO, PHY/link, and helper macro definitions used by the `nosy` snoop driver. It is the hardware register contract for programming TI PCILynx IEEE 1394 controllers.

## Important APIs/Data Structures
The file defines register offsets such as `PCI_INT_STATUS`, `DMA0_CURRENT_PCL`, `DMA0_CHAN_CTRL`, `FIFO_SIZES`, `LINK_CONTROL`, `LINK_PHY`, and `LINK_INT_STATUS`. It also defines bit masks for PCI interrupts, DMA channel state/control, PCL commands and branch conditions, FIFO flushes, word compare filters, link control state, PHY register access, and link interrupt causes. Helper macros such as `DMA_BREG()`, `DMA_SREG()`, `DMA_CHAN_CTRL(chan)`, and `LINK_PHY_ADDR(addr)` derive per-channel or packed register values.

## Control Flow
This file has no runtime control flow. Its constants are used by `nosy.c` when constructing PCL descriptors, configuring receive DMA, clearing interrupts, selecting PHY registers, enabling snoop mode, and decoding DMA/link interrupt status.

## Dependencies
The header has no includes of its own and assumes normal kernel integer and bit-shift semantics at the inclusion site. It is tightly coupled to PCILynx hardware documentation and the physical PCL layout used in `nosy.c`.

## Integration Points
`nosy.c` is the direct consumer. The definitions map onto MMIO reads and writes through the driver's `reg_read()`, `reg_write()`, and `reg_set_bits()` helpers. They do not overlap with the OHCI register map in `ohci.h`.

## Risks
Because these constants directly encode hardware offsets and bit positions, any mismatch produces silent hardware misprogramming. Many names mirror the specification's unusual spelling and abbreviations, which preserves traceability but makes accidental misuse easier. The macros do not type-check channel bounds or value widths. Register access ordering requirements are handled by caller code, not by this header.

## Test/Build Signals
Build signals are successful compilation of `nosy.c` against the macro names. Runtime validation comes from PCILynx cards entering snoop mode, DMA0 halting after packet capture, correct interrupt classification, and no register access failures during probe/remove. There is no standalone unit test coverage for this header.
