# Research: sources/linux/fs/iomap/internal.h

## Purpose
This private header shares internal iomap helper declarations between implementation files. It is not part of the public filesystem-facing `linux/iomap.h` API; it centralizes small limits and cross-file completion helpers used by read, writeback, and direct-I/O paths.

## Important APIs and Data Structures
`IOEND_BATCH_SIZE` sets the batching threshold used by ioend completion logic. `iomap_max_bio_size` returns `BIO_MAX_SIZE` for ordinary I/O and `max_integrity_io_size` for integrity-protected mappings marked with `IOMAP_F_INTEGRITY`. The header declares `iomap_finish_ioend_buffered_read`, `iomap_finish_ioend_direct`, and `iomap_bio_read_folio_range_sync`. The read helper has a `CONFIG_BLOCK` stub that warns and returns `-EIO` when block support is absent.

## Control Flow
There is no standalone runtime flow. The key decision is in `iomap_max_bio_size`: callers building bios consult the iomap flags to avoid creating bios larger than the integrity metadata allocation limit. The conditional read helper declaration lets non-block builds compile users while preserving a hard failure if the helper is accidentally reached.

## Dependencies
The header assumes definitions from block and iomap headers are already in scope, including `struct iomap`, `struct iomap_iter`, `struct iomap_ioend`, `struct folio`, `BIO_MAX_SIZE`, and integrity queue-limit helpers.

## Integration Points
`direct-io.c`, `ioend.c`, and buffered read/writeback files include this header for shared limits and completion functions. It is the bridge between direct I/O completion and ioend completion without exposing those internals to filesystem drivers.

## Risks
Changing `IOEND_BATCH_SIZE` affects writeback and completion latency. Misusing `iomap_max_bio_size` for non-integrity I/O could reduce throughput, while ignoring it for integrity I/O risks allocation or verification failures.

## Test and Build Signals
Build signals include both `CONFIG_BLOCK=y` and blockless configurations. Runtime-sensitive coverage includes integrity-enabled reads/writes, large bio construction, and ioend completion batching under heavy writeback.
