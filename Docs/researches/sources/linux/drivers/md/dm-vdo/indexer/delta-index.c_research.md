# Research: sources/linux/drivers/md/dm-vdo/indexer/delta-index.c

## Purpose
`delta-index.c` implements a compact sorted key-value index encoded as delta-compressed bitstreams. It supports mutable in-memory indexes, immutable page-backed indexes, persistence save/restore, entry search/insert/remove/update, collision records, page packing, and statistics.

## Important APIs/Data Structures
- Internal constants define bit-field limits, guard bytes/bits, maximum list size, collision-name size, immutable header width, and save-file magic.
- `struct delta_index_header` and `struct delta_page_header` define saved zone and immutable page headers.
- Mutable indexes allocate `delta_zone` arrays, per-list headers, temporary offsets, and memory buffers.
- Immutable `delta_index_page` instances wrap a caller-provided page buffer as a one-zone `delta_index`.
- Public APIs implement initialization, reset/free, page packing/init, save/restore, guard-list checks, entry iteration/search/value access, mutation, stats, sizing, and logging.

## Control Flow
Initialization divides lists among zones, computes Huffman-style coding constants from mean delta, allocates zone memory, and resets lists with guard regions. Search starts at a saved offset when possible, then `uds_next_delta_index_entry()` decodes successive payload/delta entries until the target key or end. Insert chooses normal, end, before-existing, or collision insertion, grows/rebalances bit memory when needed, and encodes affected entries. Remove deletes the current entry and may merge its delta into the next entry. Packing computes how many lists fit in an immutable page, writes the page header and offset table, copies bitstreams, and writes guard bytes. Save writes a zone header and list sizes before flushing non-empty list payloads; restore validates all zone headers/sizes, rebalances target zones, and copies list data into the correct zone.

## Dependencies
The file uses Linux bit operations, unaligned endian access, compiler hints, limits, and log2 helpers. Local dependencies include CPU prefetch, UDS errors, logging, allocation, numeric encode/decode helpers, assertions, string/time utilities, configuration constants, buffered IO, and indexer record-name sizes.

## Integration Points
`chapter-index.c` uses delta indexes for open mutable chapter indexes and immutable chapter index pages. `geometry.c` calls sizing helpers to derive index pages per chapter. `config.h` supplies `MAX_ZONES` for load tracking. Buffered reader/writer APIs connect save/restore to persistent index storage.

## Risks
- Bit-level movement and field extraction depend on guard bytes and exact size limits; corrupt headers or missing guards can otherwise lead to overreads.
- Mutable operations assume callers use entries returned by the search APIs and do not mutate immutable page entries.
- Rebalancing moves memory while preserving bit offsets; off-by-one errors can corrupt adjacent delta lists or guards.
- Collision entries encode full record names after a zero delta, so duplicate/collision semantics are subtle.
- Save/restore must keep zone/list counts, tags, list sizes, and byte/bit offsets consistent across streams.

## Test/Build Signals
High-value tests include round-trip insert/search/remove/update, collision insert/search/remove, immutable page pack/init/search, restore from multiple zones, corrupted page/header/list rejection, overflow paths, guard-list verification, and size-estimation sanity. Build signals include no warnings around packed structures, unaligned access, or `__must_check` status propagation.
