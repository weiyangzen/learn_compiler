# Research: sources/gcc/libgfortran/io/unit.c

## Purpose
`unit.c` owns libgfortran’s unit registry, locking model, `NEWUNIT` allocation, preconnected standard units, and internal-unit setup. It is the central authority for mapping Fortran unit numbers to live `gfc_unit` objects and for coordinating safe concurrent access to those objects.

## Important APIs/data structures
- Public unit lifecycle APIs: `find_unit`, `find_or_create_unit`, `get_unit`, `unlock_unit`, `close_unit`, `close_units`, `init_units`, `unit_truncate`, `filename_from_unit`, `finish_last_advance_record`, `newunit_alloc`, `newunit_free`.
- Global registry state:
  - `unit_root`: treap root containing all units.
  - `unit_cache[CACHE_SIZE]`: small hot cache for recent unit lookups.
  - `unit_rwlock`: master tree/cache lock.
  - `newunits`, `newunit_size`, `newunit_lwi`: negative unit-number allocator state for `OPEN(NEWUNIT=...)` and internal files.
  - `max_offset`, `default_recl`: global record-size bounds.
- Core structure: `gfc_unit`, whose fields include tree links, priority, lock, waiting count, closed flag, unit number, stream pointer, filename, format state, and I/O mode metadata.
- Internal algorithms: the registry uses a treap with `priority`, `rotate_left`, `rotate_right`, `insert`, and `delete_treap`.

## Control flow
- Initialization starts in `init_units`, which sets locale helpers, initializes locks, computes `max_offset` and `default_recl`, creates preconnected stdin/stdout/stderr units, and inserts sentinel internal units for `GFC_INTERNAL_UNIT` and `GFC_INTERNAL_UNIT4`.
- Lookup flows through `get_gfc_unit`, which:
  - acquires `unit_rwlock` in read mode,
  - checks the small cache,
  - searches the treap,
  - upgrades to write mode if creation or cache insertion is needed,
  - manages waiter counts if the unit lock is temporarily unavailable,
  - returns with the unit’s private lock held.
- `find_unit` and `find_or_create_unit` are thin wrappers over `get_gfc_unit`.
- `get_unit` interprets `st_parameter_dt` to decide between external and internal-unit paths:
  - internal units get a temporary negative unit number via `newunit_alloc`,
  - are bound to the caller’s character storage by `set_internal_unit`,
  - and have `fbuf_init` applied immediately.
  - external negative unit numbers are only accepted if already allocated by `NEWUNIT`.
- `check_for_recursive` performs a lock-probe against existing external units and flags same-thread reentrant I/O, except when `child_dtio` is active.
- Closing flows through `close_unit_1`, which shuts down async state, completes pending non-advancing output, closes the stream, removes the unit from cache and treap, releases format/fbuf state, returns `NEWUNIT` numbers to the allocator, and either frees the unit immediately or leaves destruction to a waiting thread.
- `close_units` repeatedly removes the treap root at process shutdown and tears down locale state afterward.
- `unit_truncate` is the high-level file truncation helper used after sequential writes and endfile handling; it flushes formatted buffers before delegating to the stream backend.

## Dependencies
- `io.h` provides `gfc_unit`, `st_parameter_dt`, error generation, options, locking macros, and descriptor helpers.
- `fbuf.h` is used for formatted-buffer setup, seeks, flushes, destruction, and end-of-record completion.
- `format.h` contributes format hash-table cleanup.
- `unix.h` supplies stream constructors for preconnected and internal units, plus `struncate` and `sclose`.
- `async.h` supplies async-unit shutdown.
- Several helper functions consumed here, such as `init_loop_spec`, are implemented in other I/O sources but are used only to configure internal array I/O.

## Integration points
- `transfer.c` relies on `get_unit`, `unlock_unit`, `unit_truncate`, `check_for_recursive`, and `newunit_free` for statement setup and teardown.
- `unix.c` provides the `stream` instances attached to each unit, including stdin/stdout/stderr and memory-backed internal-file streams.
- OPEN/CLOSE/INQUIRE-style logic elsewhere in libgfortran shares this unit registry, so registry invariants here affect the entire runtime, not just transfer statements.
- The compiler-visible semantics of `OPEN(NEWUNIT=...)` are implemented through the `newunits` allocator in this file.

## Risks
- The locking contract is nontrivial and documented in detail at the top of the file. Violating the order between `unit_rwlock`, per-unit locks, waiter counters, and `closed` checks can introduce deadlocks or use-after-free races.
- Internal units reuse the same `gfc_unit` infrastructure as external units but with temporary negative numbers and borrowed user buffers. Cleanup mistakes can corrupt later internal-file operations.
- The treap and cache must stay consistent during close/reopen races. Bugs here can surface as duplicate units, stale cache hits, or leaks.
- `newunit_alloc` and `newunit_free` are simple but global; any missed free of a temporary unit number will cause silent allocator growth and possible semantic drift in unit-number reuse.

## Test/build signals
- The file contains extensive concurrency commentary and waiter-count logic, which is a strong signal that multithreaded I/O tests matter even if the common path is single-threaded.
- Build portability matters around locale handling because the code has separate `HAVE_POSIX_2008_LOCALE` and legacy `setlocale` synchronization paths.
- Regression tests should exercise preconnected units, internal unit I/O, `NEWUNIT` allocation/reuse, recursive-I/O diagnostics, concurrent open/close/flush behavior, and sequential write truncation after endfile transitions.
