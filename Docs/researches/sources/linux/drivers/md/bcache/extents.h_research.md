# Research: sources/linux/drivers/md/bcache/extents.h

## Purpose
`extents.h` declares the bcache extent and btree-pointer key operation tables plus direct validation and formatting helpers used outside `extents.c`.

## Important APIs/Data Structures
- Declares `extern const struct btree_keys_ops bch_btree_keys_ops`.
- Declares `extern const struct btree_keys_ops bch_extent_keys_ops`.
- Forward declares `struct bkey` and `struct cache_set`.
- Declares `bch_extent_to_text()`, `__bch_btree_ptr_invalid()`, and `__bch_extent_invalid()`.

## Control Flow
- The header has no executable control flow beyond providing symbols to consumers.
- Runtime behavior comes from clients selecting the appropriate `btree_keys_ops` table for leaf or interior nodes.

## Dependencies
- Requires `struct btree_keys_ops` to be visible to includers through other bcache headers such as `btree.h`/`bset.h`.
- Validation helpers depend on cache-set and key structures provided elsewhere.

## Integration Points
- `btree.c` uses the operation tables when initializing node key sets.
- `journal.c` uses `__bch_extent_invalid()` while marking replayed keys.
- `debug.c` uses `bch_extent_to_text()` for debugfs output.
- Other bcache diagnostics can use the text formatter and validators without linking directly to implementation details.

## Risks
- Operation tables are global contracts; changing callback semantics affects btree insertion, sorting, GC, and cache lookup behavior.
- The direct validation helpers bypass `struct btree_keys` context, so callers must provide the correct cache set and key type.

## Test/Build Signals
- Header correctness is validated by compilation of btree, journal, and debug code.
- Runtime validation depends on the implementation reports for `extents.c` and traversal/insertion tests that exercise both key operation tables.
