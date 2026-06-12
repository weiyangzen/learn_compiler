# Research: sources/linux/drivers/mtd/nand/bbt.c

## Purpose

This file implements the generic in-memory NAND Bad Block Table helpers. It allocates a compact bitmap-backed cache, reads and writes per-eraseblock status values, and provides a placeholder update hook for future on-flash BBT support.

## Important APIs/Data Structures

- `nanddev_bbt_init` allocates `nand->bbt.cache` with enough bits for all eraseblocks.
- `nanddev_bbt_cleanup` frees the cache.
- `nanddev_bbt_update` currently returns success without writing anything to flash.
- `nanddev_bbt_get_block_status` and `nanddev_bbt_set_block_status` pack and unpack `enum nand_bbt_block_status` values from the bitmap.
- `NAND_BBT_BLOCK_NUM_STATUS` determines the number of representable status values, and `fls()` determines bits per eraseblock.

## Control Flow

- During NAND initialization, callers allocate the BBT cache for `nanddev_neraseblocks(nand)` entries.
- `get_block_status` validates the entry index, locates the containing unsigned long, shifts out the entry, handles cross-word entries, and masks to the status width.
- `set_block_status` validates the index, clears the old bitfield, writes the new status, and updates the next word if the entry crosses an unsigned-long boundary.
- Cleanup simply frees the bitmap memory.

## Dependencies

- Uses generic NAND helpers from `<linux/mtd/nand.h>`, especially `nanddev_neraseblocks`.
- Uses kernel bitmap allocation/free helpers and bitfield macros such as `GENMASK`.
- The higher-level generic NAND core in `core.c` consumes these helpers for lazy bad-block caching.

## Integration Points

- `nanddev_isbad`, `nanddev_markbad`, and `nanddev_isreserved` in the NAND core use this cache when initialized.
- Low-level NAND drivers still provide the actual `isbad` and `markbad` operations; this file only stores cached status.
- Future persistent BBT support would likely extend `nanddev_bbt_update`.

## Risks

- The current `nanddev_bbt_update` is a no-op, so status changes are not persisted by this layer.
- Bit packing crosses word boundaries; off-by-one errors would corrupt neighboring block states.
- Callers must not use the accessors before `nanddev_bbt_init` succeeds.
- `-ERANGE` protects invalid entries, but callers need to propagate it correctly.

## Test/Build Signals

- Build signal: exported GPL symbols should link into `nandcore.o`.
- Unit-style signal: setting and getting all statuses around `BITS_PER_LONG` boundaries should round-trip correctly.
- Integration signal: marking a block bad through `nanddev_markbad` should update the in-memory BBT and MTD bad-block stats.
