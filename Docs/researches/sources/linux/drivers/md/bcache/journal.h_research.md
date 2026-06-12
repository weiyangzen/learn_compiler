# Research: sources/linux/drivers/md/bcache/journal.h

## Purpose
`journal.h` documents and declares bcache's journal model, runtime journal state, replay state, per-cache-device journal bucket metadata, and journal public APIs.

## Important APIs/Data Structures
- `struct journal_replay` stores replay list linkage, optional pin pointer, and an inline variable-sized `struct jset`.
- `struct journal_write` stores one staged or in-flight jset, owning cache set, waitlist, dirty flag, and need-write flag.
- `struct journal` is embedded in `struct cache_set` and holds locks, flush state, waitlists, IO closure, delayed work, free-block count, sequence number, pin FIFO, current journal key, and two `journal_write` buffers.
- `struct journal_device` is embedded in `struct cache` and records per-journal-bucket max sequence numbers, current/last indexes, and reusable read/write bio storage.
- Macros define `BTREE_FLUSH_NR`, `journal_pin_cmp()`, `JOURNAL_PIN`, and `journal_full()`.
- Declares public APIs for journaling keys, switching writes, marking/replaying recovery entries, metadata journaling, allocation/free, and space reservation.

## Control Flow
- The header comment describes circular journal buckets, ordered key replay, open journal pin refcounts, reclaim using the oldest open sequence, and full-journal behavior that flushes dirty btree nodes.
- Runtime code uses two `journal_write` buffers, switching with `bch_journal_next()` after a write is submitted.
- `journal_full()` treats either no free blocks or insufficient pin FIFO space as full.

## Dependencies
- Uses on-disk `struct jset`, `BKEY_PADDED`, FIFO macros, closure waitlists, delayed work, spinlocks, bios, bio vectors, and bcache `struct keylist`.
- Depends on btree writes taking and releasing journal pin references as described in the file comment.

## Integration Points
- `request.c` uses `bch_journal()` and `bch_journal_meta()` for data and flush/meta operations.
- `btree.c` compares and releases journal pins from `struct btree_write`.
- Cache-set registration uses read/mark/replay APIs; shutdown uses free APIs.
- Allocator/GC behavior is coupled to journal reclaim because old journal entries cannot be overwritten while btree nodes still pin them.

## Risks
- The header explicitly calls out fragility around unjournaled `BTREE_REPLACE` operations; callers must flush btrees before certain GC/writeback metadata updates.
- Pin FIFO size is fixed and cannot be resized safely during lockless decrements.
- Journal entries must not span buckets; writers and readers must preserve this invariant.
- Any change to jset contents or root metadata fields affects recovery compatibility.

## Test/Build Signals
- Compile coverage validates that `struct journal` embeds all fields expected by `journal.c`, `btree.c`, and cache-set code.
- Recovery tests should validate the documented invariants: circular bucket reuse, pin-driven reclaim, two-buffer write staging, and btree flush under journal pressure.
