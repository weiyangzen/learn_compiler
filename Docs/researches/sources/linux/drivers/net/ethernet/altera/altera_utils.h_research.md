# Research: sources/linux/drivers/net/ethernet/altera/altera_utils.h

## Purpose

This header declares the Altera TSE MMIO bit utility functions implemented in `altera_utils.c`.

## Important APIs/Data Structures

- `tse_set_bit(void __iomem *ioaddr, size_t offs, u32 bit_mask)`
- `tse_clear_bit(void __iomem *ioaddr, size_t offs, u32 bit_mask)`
- `tse_bit_is_set(void __iomem *ioaddr, size_t offs, u32 bit_mask)`
- `tse_bit_is_clear(void __iomem *ioaddr, size_t offs, u32 bit_mask)`

There are no data structures in this header; it only exposes function prototypes.

## Control Flow

The header has no runtime control flow. It enables other translation units to call the read-modify-write helpers and bit predicates.

## Dependencies

It includes Linux compiler and type headers for `__iomem`, `size_t`, and `u32`.

## Integration Points

`altera_tse_main.c` includes this header to manipulate MAC command and status registers. `altera_utils.c` includes it to keep definitions aligned with declarations.

## Risks

The API does not encode locking, register width, or allowed offsets, so correct use depends on caller discipline. Since these helpers perform MMIO register updates, misuse can alter hardware state outside the intended bit mask if the base or offset is wrong.

## Test/Build Signals

Compilation checks prototype consistency. Runtime confidence comes from driver paths that call these helpers during MAC reset, initialization, and receive-mode changes.
