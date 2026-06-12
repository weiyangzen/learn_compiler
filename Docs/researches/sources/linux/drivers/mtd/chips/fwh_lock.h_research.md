# Research: sources/linux/drivers/mtd/chips/fwh_lock.h

## Purpose
This header provides firmware hub specific lock and unlock helpers for CFI command-set drivers. It replaces normal block lock operations with writes to firmware hub lock registers located below the flash window.

## Important APIs and Data Structures
- Lock state enum: `enum fwh_lock_state`, with unlocked, deny-write, immutable, and deny-read values.
- Operation thunk: `struct fwh_xxlock_thunk`, carrying register value and flash state.
- Helpers: `fwh_xxlock_oneblock`, `fwh_lock_varsize`, `fwh_unlock_varsize`, and `fixup_use_fwh_lock`.
- Constants: `FWH_XXLOCK_ONEBLOCK_LOCK` and `FWH_XXLOCK_ONEBLOCK_UNLOCK`.

## Control Flow
`fixup_use_fwh_lock` installs `fwh_lock_varsize` and `fwh_unlock_varsize` into an existing `mtd_info`. Those functions call `cfi_varsize_frob`, which walks the requested erase-region blocks and invokes `fwh_xxlock_oneblock`.

For each block, the helper validates that `chip->start` is at least `0x400000`, maps the logical block address to the FWH lock-register address four MiB below the chip area with bit 1 set, acquires the chip mutex, gets the chip in `FL_LOCKING`, writes the lock-state value, restores the old state, and releases the chip.

## Dependencies
This header is meant to be included by CFI command-set code that provides `get_chip`, `put_chip`, `CMD`, `struct flchip`, and CFI private state. It depends on `cfi_varsize_frob` from `cfi_util.c`.

## Integration Points
Vendor/chip fixups can call `fixup_use_fwh_lock` after MTD creation to override `_lock` and `_unlock`. The helper integrates with the generic CFI erase-region iterator rather than duplicating block-range validation.

## Risks
The code explicitly says interleaved firmware hub chips are untested and likely fail. The lock-register address math subtracts `0x400000` and refuses chips below that boundary, but unusual map offsets remain risky. Because it writes registers rather than flash array status, it does not poll for completion.

## Test and Build Signals
Build coverage comes from command-set drivers that include this header. Runtime signals are notice logs saying the FWH method is in use, successful lock/unlock calls over variable erase regions, and correct protection behavior on firmware hub hardware without corrupting normal flash data.
