# Research: sources/linux/drivers/md/bcache/journal.c

## Purpose
`journal.c` implements bcache's journal read/recovery, replay, runtime journal writes, journal-space reclamation, pin tracking, and metadata journal entries. It protects btree leaf insertions by writing ordered key sets before they are committed to the btree.

## Important APIs/Data Structures
- Public functions include `bch_journal_read()`, `bch_journal_mark()`, `bch_journal_replay()`, `bch_journal_space_reserve()`, `bch_journal_next()`, `bch_journal()`, `bch_journal_meta()`, `bch_journal_free()`, and `bch_journal_alloc()`.
- Uses `struct journal_replay` to hold jsets read during registration.
- Uses `struct journal`, `struct journal_write`, and `struct journal_device` from `journal.h`.
- Tracks open journal entries with `c->journal.pin`, a FIFO of `atomic_t` refcounts.
- Maintains per-journal-bucket sequence numbers in `ca->journal.seq[]` and current/last bucket indexes for circular reclamation.

## Control Flow
- Startup reading scans journal buckets in golden-ratio hash order, falls back to linear search, then binary-searches and reverse-scans surrounding buckets to collect valid jsets.
- `journal_read_bucket()` reads bucket chunks, validates magic, size, checksum, and sequence recency, de-duplicates or expires entries using `last_seq`, and inserts replay entries in increasing sequence order.
- `bch_journal_mark()` walks replay entries newest-to-oldest, reconstructs pin FIFO entries, pins pointed-to buckets, and marks keys through initial btree GC marking.
- `bch_journal_replay()` validates contiguous sequence numbers and reinserts each replayed key into the btree with its journal pin, then decrements replay pins and frees replay entries.
- Runtime `bch_journal()` reserves room with `journal_wait_for_write()`, appends keylist bytes to the current jset, increments the current pin ref, and either forces an immediate write for parent closures or queues delayed flush work.
- Journal writes fill root/uuid/prio metadata into the jset, checksum it, submit PREFLUSH/FUA metadata writes to journal bucket positions, advance pointer offsets, decrement the staging pin, switch buffers via `bch_journal_next()`, and reclaim reusable buckets.
- If space or pin FIFO entries run low, reclaim flushes btree nodes that pin the oldest journal entry before retrying.

## Dependencies
- Internal headers: `bcache.h`, `btree.h`, `debug.h`, and `extents.h`.
- Depends on btree insert/write semantics for replay and pin release.
- Uses jset/bset checksum helpers, keylist helpers, bucket/sector conversion, closure waitlists, delayed work, bios, spinlocks, and tracepoints.
- Error paths use cache-set error reporting for journal IO failures.

## Integration Points
- Request cache inserts call `bch_journal()` before btree insertion unless they are replacement operations.
- Btree leaf dirty writes hold journal refs and wake journal waiters when flushed.
- Root changes and metadata-only flushes use `bch_journal_meta()`.
- Cache-set registration calls journal read, mark, replay, and allocation/free paths.
- GC and writeback rely on comments here noting that replacement operations are not journaled and therefore need btree flush workarounds.

## Risks
- Journal replay depends on sequence continuity; missing entries produce `-EIO`.
- The pin FIFO cannot safely resize while refcounts are decremented locklessly, so journal-full handling must flush btree nodes promptly.
- `btree_flush_write()` scans cached btree nodes for exact oldest-pin references and races intentionally with concurrent btree writes; journal-flush bits prevent unsafe freeing.
- `bch_journal()` returns `NULL` when IO is disabled or cache sync is off, so callers must handle unjournaled insertion semantics.
- Large keylists that cannot fit in an empty journal write would deadlock; request-side keylist allocation explicitly bounds this.

## Test/Build Signals
- Build coverage requires closure callbacks, bio use, FIFO macros, and jset layouts to match kernel and bcache interfaces.
- Runtime signals include journal read diagnostics, bad checksum/size/magic messages, journal full tracepoints, journal write tracepoints, and replay summary logs.
- Recovery tests should cover clean shutdown, unclean journal replay, missing journal sequence detection, journal wraparound, full journal pressure, and root metadata journaling.
