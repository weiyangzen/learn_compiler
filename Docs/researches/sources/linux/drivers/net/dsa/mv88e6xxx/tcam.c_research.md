# Research: sources/linux/drivers/net/dsa/mv88e6xxx/tcam.c

## Purpose

This file implements TCAM table management for mv88e6xxx hardware. It provides ordered software tracking of TCAM entries, hardware insert/delete with row moves, full and per-entry flush operations, and family-specific entry programming for 6390 and 6393-class TCAMs.

## Important APIs and Data Structures

- `mv88e6xxx_tcam_entry_find()` searches `chip->tcam.entries` by flower cookie.
- `mv88e6xxx_tcam_entry_add()` inserts an entry in priority order and programs hardware.
- `mv88e6xxx_tcam_entry_del()` removes an entry, compacts later entries forward, flushes stale rows, and frees the entry.
- `mv88e6390_tcam_ops` and `mv88e6393_tcam_ops` expose `entry_add` and `flush_tcam` callbacks.
- TCAM programming uses `struct mv88e6xxx_tcam_entry`, with `key.frame_data`, `key.frame_mask`, source port vector fields, priority, cookie, hardware index, and destination port vector action.

## Control Flow

Table operations issue commands through the TCAM operation register and wait for the busy bit to clear. Add checks for table capacity, inserts the new entry into the software list based on priority, moves lower-priority hardware rows down when needed, flushes the target hardware index, and calls the chip-specific `entry_add()` callback. Delete flushes the removed row, moves subsequent rows forward, flushes the final stale row, removes the list node, and frees memory.

The 6390 entry add flow programs page 2 actions, page 1 match bytes, and page 0 match bytes plus source port vector and frame-type mask fields. The 6393 flow first selects extension block 0/port 0 and then reuses the 6390 programming sequence.

## Dependencies

The file depends on Linux list APIs plus internal `chip.h` and `tcam.h`. It calls generic register helpers with `chip->info->tcam_addr`, port mask helpers, and chip TCAM operation callbacks through `chip->info->ops->tcam_ops`.

## Integration Points

`tcflower.c` allocates and populates TCAM entries, then calls these add/delete/find helpers. Chip setup code uses the exported TCAM ops structures. Port setup must enable TCAM mode separately through port helpers before TCAM rules can affect traffic.

## Risks

Hardware row moves are multi-step; failures can leave software list order and hardware contents inconsistent. `mv88e6xxx_tcam_entry_del()` frees the entry, so callers must not reuse it afterward. Capacity checks only inspect the last tracked entry. Match offsets and page sizes must remain aligned with hardware layout. The 6393 implementation currently uses only block 0/port 0.

## Test and Build Signals

Build with TCAM-capable chip support validates callbacks and structures. Runtime signals include adding rules at different priorities, deleting middle rules and checking compaction, full TCAM flush on setup/teardown, and traffic tests proving trap or destination-vector actions match expected packets.
