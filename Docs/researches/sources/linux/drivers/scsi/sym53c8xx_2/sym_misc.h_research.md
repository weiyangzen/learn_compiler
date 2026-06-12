# Research: sources/linux/drivers/scsi/sym53c8xx_2/sym_misc.h

## Purpose
`sym_misc.h` supplies small utility primitives for the Symbios 53C8XX driver: a doubly linked queue type modeled after CAM/VMS queues, simple bitmap access macros, pointer casting helpers, and a compile-time logarithm helper.

## Important APIs/Data Structures
- `SYM_QUEHEAD` is a two-pointer circular queue node used as both list head and embedded link.
- Queue helpers include `sym_que_init()`, `sym_que_first()`, `sym_que_last()`, `sym_que_empty()`, `sym_que_splice()`, `sym_que_move()`, `sym_remque_head()`, and `sym_remque_tail()`.
- Queue insertion/removal macros include `sym_insque()`, `sym_remque()`, `sym_insque_head()`, and `sym_insque_tail()`.
- `sym_que_entry()` wraps `container_of()` for recovering an enclosing object from an embedded queue link.
- `FOR_EACH_QUEUED_ELEMENT` iterates a queue using raw queue pointers.
- Bitmap macros `sym_set_bit()`, `sym_clr_bit()`, and `sym_is_bit()` operate on `u32` storage.
- `_LGRU16_()` computes a rounded-up base-2 logarithm for compile-time 16-bit constants.

## Control Flow
This header is inline-only. Queue heads are initialized to point at themselves. Insertions link a new node between supplied predecessor and successor nodes, while removals relink neighbors without reinitializing the removed node. Head and tail removal helpers return `NULL`/zero when the queue is empty. `sym_que_splice()` links the members of one circular list after another head; `sym_que_move()` transfers all entries from one head to another and leaves the origin empty.

## Dependencies
- Kernel `container_of()` and integer types from headers included before or around this file.
- Symbios control blocks embed `SYM_QUEHEAD` in `sym_hipd.h` for free, busy, completion, waiting, and started command queues.

## Integration Points
- Used by the Symbios CCB, LCB, and HCB queue management code to avoid Linux `list_head` naming and preserve the driver's CAM-derived queue style.
- Embedded in command scheduling and completion paths where queue operations happen under driver locks.
- Bitmap helpers support compact state maps used by the driver without importing a larger bitops abstraction into this private layer.

## Risks
- `sym_remque()` does not poison or self-reinitialize removed nodes, so double removal or stale-link reuse can corrupt queue state.
- `FOR_EACH_QUEUED_ELEMENT` is not safe against deletion of the current element unless callers save the next pointer themselves.
- Bitmap macros assume `p` points to `u32`-aligned storage and use plain non-atomic read/modify/write operations.
- `_LGRU16_()` is intended for constants; using it with side-effecting expressions would be unsafe and hard to read.

## Test/Build Signals
- Build requires `container_of` and `u32` to be visible through surrounding includes.
- Queue validation should cover empty queues, head/tail insertion and removal, splicing non-empty lists, moving empty and non-empty lists, and embedded-object recovery.
- Runtime signals of queue misuse include lost CCBs, corrupted free/busy lists, stuck completions, or crashes during command abort/reset paths.
