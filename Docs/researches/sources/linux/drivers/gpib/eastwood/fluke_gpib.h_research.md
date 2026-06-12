# Research: sources/linux/drivers/gpib/eastwood/fluke_gpib.h

## Purpose
This header defines Fluke CB7210 hardware state, register constants, paged-register helpers, bus-status bits, auxiliary commands, and transfer counter geometry used by `fluke_gpib.c`.

## Important APIs/Data Structures
`struct fluke_priv` is the private board state: embedded `nec7210_priv`, resource pointers, IRQ number, DMA channel, DMA staging buffer and size, and write-transfer counter mapping. Inline helpers include `fluke_read_byte_nolock`, `fluke_write_byte_nolock`, `fluke_paged_read_byte`, and `fluke_paged_write_byte`. Enums define CB7210 paged registers, IFC interrupt bits, source handshake states, data-in status, bus status line bits, and auxiliary commands such as `AUX_RTL2`, `AUX_NBAF`, `AUX_LO_SPEED`, and `AUX_HI_SPEED`.

## Control Flow
The header's executable flow is limited to inline MMIO and paged register access. Paged access locks `nec_priv->register_page_lock`, writes a page-select command to `AUXMR`, waits briefly, then reads or writes the target register before unlocking.

## Dependencies
It includes DMAengine, MMIO, delay, interrupt, and `nec7210.h`. The helpers assume `nec7210_priv->mmiobase`, `offset`, and `register_page_lock` have been initialized by attach code.

## Integration Points
`fluke_gpib.c` uses this header for all board-specific register access and state. The common NEC7210 layer calls back into the read/write-byte functions indirectly through `nec7210_priv`.

## Risks
The `_nolock` helpers require callers to hold `register_page_lock`; misuse can race page selection or direct register access. Paged register access relies on a fixed `udelay(1)` and on the chip auto-clearing pages after reads. Constants such as `write_transfer_counter_mask` must match hardware width.

## Test/Build Signals
Compile-time signals are correct type visibility for DMA and NEC7210 state. Runtime signals include stable paged reads/writes under interrupt load, correct bus line decoding, and expected write counter wrap/masking behavior.
