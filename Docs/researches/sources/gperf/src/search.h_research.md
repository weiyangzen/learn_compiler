# Research: sources/gperf/src/search.h

## Purpose
`search.h` declares the `Search` class that performs gperf's optimization pipeline: select distinguishing key positions, introduce alpha increments when needed, compute associated character values, deduplicate equivalent keywords, and assign final collision-free hash values.

## Important APIs/data structures
- `class Search`
  - constructor `Search(KeywordExt_List *list)`
  - destructor `~Search()`
  - `void optimize()`: top-level optimization entry point
- Major private phases:
  - `prepare()`
  - `find_positions()`
  - `find_alpha_inc()`
  - `prepare_asso_values()`
  - `find_asso_values()`
  - `find_good_asso_values()`
  - `sort()`
- Supporting analysis methods:
  - `compute_alpha_size(...)`
  - `compute_alpha_unify(...)`
  - `init_selchars_tuple(...)`, `init_selchars_multiset(...)`, `delete_selchars()`
  - `count_duplicates_tuple(...)`, `count_duplicates_multiset(...)`
  - `compute_partition(...)`
  - `count_possible_collisions(...)`
  - `unchanged_partition(...)`
  - `compute_hash(...)`
- Exposed state used downstream:
  - `_head`, `_total_keys`, `_max_key_len`, `_min_key_len`
  - `_hash_includes_len`
  - `_key_positions`
  - `_alpha_inc`, `_alpha_size`, `_alpha_unify`
  - `_max_selchars_length`, `_total_duplicates`
  - `_occurrences`, `_asso_values`

## Control flow
The intended lifecycle is:
1. construct with a keyword list,
2. call `optimize()`,
3. consume the now-optimized public fields from downstream output code,
4. destroy the object to release allocated tables and optionally dump debug diagnostics.

The header also makes clear that optimization is staged and that duplicate handling is not an afterthought: `_total_duplicates`, `_alpha_unify`, and `Bool_Array *_collision_detector` are first-class state.

## Dependencies
- `keyword-list.h` for `KeywordExt_List` and `KeywordExt`.
- `positions.h` for key-position selection.
- `bool-array.h` for sparse collision detection.
- Forward declaration `struct Partition` for the partitioning strategy used during associated-value search.

## Integration points
- `options.cc` supplies all behavioral knobs read indirectly through the global `option`.
- `output.cc` consumes the optimized list and the public search results to generate code.
- `KeywordExt` methods such as `init_selchars_tuple` and `init_selchars_multiset` are essential collaborators even though their definitions are outside this file subset.

## Risks
- The class intentionally exposes many internal results as public fields, which simplifies downstream access but weakens encapsulation.
- The algorithm depends on multiple undocumented external invariants from `KeywordExt` and list helpers; breakage there will surface inside search.
- Memory ownership is spread across raw pointers for arrays, partitions, and duplicated keyword lists.

## Test/build signals
- Tests should cover all declared stages through `optimize()` rather than attempting to isolate only one helper.
- The API shape implies integration tests for duplicate-heavy inputs, case-insensitive inputs, fixed key positions, random initialization, and size/jump tuning.
- Successful compilation requires consistency with container helpers (`Bool_Array`, list sort/copy helpers, `KeywordExt` methods) used in `search.cc`.
