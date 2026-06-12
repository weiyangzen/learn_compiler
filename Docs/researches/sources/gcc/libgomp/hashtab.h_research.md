# Research: sources/gcc/libgomp/hashtab.h

## Purpose
`hashtab.h` is a private header-only template for expandable open-addressing hash tables. It is meant to be included by specific runtime subsystems after defining element type and allocation hooks.

## Important APIs/Data Structures
- Core types: `hashval_t`, `struct htab`, `htab_t`, and `enum insert_option`.
- Reserved sentinels: `HTAB_EMPTY_ENTRY` and `HTAB_DELETED_ENTRY`.
- Probe helpers and sizing logic: `prime_tab`, `higher_prime_index`, `htab_mod`, `htab_mod_m2`.
- Main operations: `htab_create`, `htab_clear`, `htab_find`, `htab_find_slot`, `htab_expand`, `htab_clear_slot`, `hash_pointer`.
- Inclusion contract requires the includer to provide `hash_entry_type`, `htab_alloc`, `htab_free`, `htab_hash`, and `htab_eq`.

## Control Flow
- Table creation chooses the next prime size from `prime_tab` and stores elements in a flexible array at the end of `struct htab`.
- Lookup uses double hashing: one primary modulus and one secondary modulus against `prime-2`.
- Insertion may trigger `htab_expand` once the occupancy crosses roughly 75 percent.
- Expansion rehashes live elements into a freshly allocated table and drops tombstones.
- Deletion uses `HTAB_DELETED_ENTRY` tombstones rather than compacting entries.

## Dependencies
- Depends on the includer to provide allocation, equality, and hashing logic.
- Uses `abort()` to guard impossible internal states such as corrupted tombstones during expansion.
- Relies on libc primitives like `memset` through the includer context.

## Integration Points
- Intended for multiple internal runtime uses without function-pointer callbacks, which keeps it cheap in hot paths.
- The plugin ABI's `GOMP_INDIRECT_ADDR_HMAP` comment suggests one direct consumer class: indirect address maps for offload support.

## Risks
- The sentinel contract reserves `0` and `1`; any includer whose element encoding collides with those values will break the table.
- Double-hash probing and tombstones are sensitive to count accounting; wrong `n_elements` or `n_deleted` updates degrade correctness quickly.
- Header-only templating makes local debugging harder because each inclusion context gets its own specialized copy.

## Test/Build Signals
- No standalone build target; correctness is observed indirectly through subsystems that instantiate the template.
- Compile-time failures usually indicate an includer forgot one of the required macros or inline functions.
- Runtime pressure points are high-load insert/delete/expand scenarios and pointer-hash stability across platforms.
