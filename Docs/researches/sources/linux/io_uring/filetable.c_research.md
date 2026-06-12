# Research: sources/linux/io_uring/filetable.c

## Purpose
`filetable.c` manages io_uring fixed-file table allocation, slot installation/removal, and automatic slot range selection.

## Important APIs/Data Structures
Key APIs are `io_alloc_file_tables()`, `io_free_file_tables()`, `__io_fixed_fd_install()`, `io_fixed_fd_install()`, `io_fixed_fd_remove()`, and `io_register_file_alloc_range()`. The table combines `io_rsrc_data` nodes with a bitmap and allocation hint.

## Control Flow
Allocation creates resource data and a bitmap. Automatic slot allocation searches for a zero bit in the configured allocation range, wrapping once to the start. Installation rejects io_uring files, validates table/slot bounds, allocates a resource node, replaces any existing node, sets the bitmap, and stores file plus flags. Removal validates the slot, resets the node, and clears the bitmap. Range registration copies userspace bounds and checks overflow.

## Dependencies
The file depends on resource helpers from `rsrc.h`, fixed-file flag helpers from `filetable.h`, io_uring file detection, ring submit locking, bitmap APIs, and userspace copy helpers.

## Integration Points
Registration paths allocate/free tables and configure ranges. Operations that produce files can call `io_fixed_fd_install()` to install into a fixed slot. Request file lookup uses `io_slot_file()` and `io_slot_flags()` from the header.

## Risks
Slot numbering differs between explicit user slots and `IORING_FILE_INDEX_ALLOC` handling: explicit slots are decremented before use. The bitmap and resource node table must stay synchronized. io_uring files are rejected to avoid recursive fixed-file registration.

## Test/Build Signals
Runtime tests should cover fixed-file registration, automatic allocation range, replacement, removal, invalid slots, and io_uring-file rejection. Build validates resource helper linkage.
