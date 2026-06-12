# Research: sources/linux/io_uring/filetable.h

## Purpose
`filetable.h` declares fixed-file table management APIs and inline helpers for encoding file capability flags in resource nodes.

## Important APIs/Data Structures
It declares allocation/free, install/remove, and range registration functions. Inline helpers include `io_file_bitmap_clear()`, `io_file_bitmap_set()`, `io_slot_flags()`, `io_slot_file()`, `io_fixed_file_set()`, and `io_file_table_set_alloc_range()`. `FFS_NOWAIT` and `FFS_ISREG` encode per-file flags in low pointer bits.

## Control Flow
Bitmap helpers update bits and allocation hints with warning checks. `io_slot_file()` masks flags out of `node->file_ptr`; `io_fixed_file_set()` stores the file pointer plus selected request flags. Range setup updates start/end and resets the allocation hint.

## Dependencies
The header depends on io_uring types and resource-node definitions from `rsrc.h`.

## Integration Points
`filetable.c` implements the declared APIs. Fixed-file lookup, fdinfo rendering, and request setup use the inline slot helpers.

## Risks
Pointer flag packing assumes file pointers have the encoded low bits available. Incorrect masks would corrupt pointers or lose flags. Bitmap helpers assume the caller has appropriate ring/table locking.

## Test/Build Signals
Fixed-file registration and request tests validate pointer/flag round-tripping. Lockdep and warnings can catch bitmap misuse.
