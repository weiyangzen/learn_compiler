# Research: sources/linux/drivers/gpib/fmh_gpib/fmh_gpib.h

## Purpose
This header defines register maps, private state, inline MMIO helpers, FIFO helpers, status bits, and auxiliary commands for the `fmh_gpib_core` driver.

## Important APIs/Data Structures
`struct fmh_priv` carries the embedded NEC7210 state, GPIB control/status resource, FIFO/DMA resource, IRQ, DMA channel and buffer, DMA burst length, FIFO base mapping, and FIFO interrupt capability flag. Inline helpers include `fmh_gpib_half_fifo_size`, `gpib_cs_read_byte`, `gpib_cs_write_byte`, `fifos_read`, and `fifos_write`. Constants define FIFO register spacing, PCI BAR indexes, placeholder PCI IDs, FIFO masks, and custom status/control bits.

## Control Flow
Inline MMIO helpers translate logical NEC7210 register numbers or FIFO register numbers into byte/word MMIO operations. `fifos_read` and `fifos_write` return or do nothing when `fifo_base` is absent, which lets unaccelerated or FIFO-less hardware paths avoid crashing.

## Dependencies
The header includes DMAengine, IO resource, PCI, MMIO, and `nec7210.h`. It assumes the C file initializes `mmiobase`, `offset`, `fifo_base`, and resource pointers before helper use.

## Integration Points
`fmh_gpib.c` uses this header for all board-specific state and hardware access. The NEC7210 core reaches `gpib_cs_read_byte` and `gpib_cs_write_byte` through function pointers stored in `nec7210_priv`.

## Risks
The `gpib_control_status_pci_resource_index` static const is declared without an explicit initializer, relying on zero initialization. Placeholder PCI IDs require downstream patching for real hardware. FIFO helpers silently no-op without `fifo_base`, which is useful for compatibility but can hide missing resource setup if used from a path that expects FIFOs.

## Test/Build Signals
Compile-time signals include successful inclusion from `fmh_gpib.c` and valid enum/inline definitions. Runtime signals include correct register offsets for platform and PCI variants, FIFO counter masking, and correct behavior when FIFO registers are absent.
