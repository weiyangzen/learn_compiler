# Research: sources/linux/include/linux/folio_batch.h

## Purpose
This header defines `struct folio_batch`, a small fixed-size container used to amortize operations over multiple folios. It supports simple append, iteration, reinitialization, release, and exceptional-entry cleanup.

## Important APIs/Data Structures
- `FOLIO_BATCH_SIZE` is 31, chosen so the batch layout plus header aligns to a power of two.
- `struct folio_batch` stores `nr`, iterator index `i`, a `percpu_pvec_drained` flag, and an array of folio pointers.
- `folio_batch_init()` initializes a fresh empty batch.
- `folio_batch_reinit()` clears count and iterator while preserving the drained flag.
- `folio_batch_count()` and `folio_batch_space()` query occupancy.
- `folio_batch_add()` appends a folio and returns remaining slots.
- `folio_batch_next()` returns the next queued folio or `NULL`.
- `folio_batch_release()` calls `__folio_batch_release()` only when non-empty.
- `folio_batch_remove_exceptionals()` removes non-folio exceptional entries.

## Control Flow
Callers initialize a batch, append folios until full or work is complete, process folios either by index or with `folio_batch_next()`, then release references and optionally reinitialize the batch for reuse.

## Dependencies
The header needs Linux types and a forward declaration of `struct folio`; release and exceptional cleanup are implemented elsewhere.

## Integration Points
It is a building block for page-cache, memory-management, and filesystem paths that operate on multiple folios at once.

## Risks
`folio_batch_add()` does not bounds-check; callers must honor `folio_batch_space()`. The order of folios can matter for some users. Reinitializing without releasing can leak references. Exceptional entries require explicit cleanup when a user may have stored them.

## Test/Build Signals
Compile users should validate inlining and struct layout assumptions. Runtime tests should cover add/count/space behavior, iteration termination, release of referenced folios, exceptional entry removal, and reuse after `folio_batch_reinit()`.
