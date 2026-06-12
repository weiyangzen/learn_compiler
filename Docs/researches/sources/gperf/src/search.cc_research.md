# Research: sources/gperf/src/search.cc

## Purpose
`search.cc` implements gperf's core perfect-hash search algorithm. It transforms an input keyword list into a collision-free hashed representation by choosing discriminating character positions, optional alpha increments, and associated values, while also collapsing equivalent keywords into duplicate chains when allowed.

## Important APIs/data structures
- `Search::prepare()`: computes basic bounds, validates keywords, and decides whether length participates in the hash.
- Position-selection layer:
  - `compute_alpha_size()`
  - `compute_alpha_unify()`
  - `init_selchars_tuple(...)`
  - `count_duplicates_tuple(...)`
  - `find_positions()`
- Alpha-increment layer:
  - `compute_alpha_size(const unsigned int *alpha_inc)`
  - `compute_alpha_unify(const Positions&, const unsigned int *alpha_inc)`
  - `init_selchars_multiset(...)`
  - `count_duplicates_multiset(...)`
  - `find_alpha_inc()`
- Associated-value layer:
  - `prepare_asso_values()`
  - `compute_partition(...)`
  - `count_possible_collisions(...)`
  - `unchanged_partition(...)`
  - `find_asso_values()`
  - `find_good_asso_values()`
  - `compute_hash(...)`
- Helper structures:
  - `EquivalenceClass`
  - `Partition`
  - `Step`
- External collaborators from other files:
  - `Hash_Table`
  - `Bool_Array`
  - `ArrayList`
  - `gl_Map`
  - `KeywordExt` list and selected-character helpers

## Control flow
`optimize()` is the top-level driver:
1. `prepare()` counts keywords, computes min/max lengths, rejects empty keywords, checks `--seven-bit`, and decides `_hash_includes_len`.
2. `find_positions()` either honors user-specified positions or greedily searches for a compact distinguishing set. It:
   - computes mandatory positions needed to distinguish near-duplicate keywords,
   - adds positions while duplicate counts improve,
   - removes non-mandatory positions when duplicates do not worsen,
   - tries replacing two positions with one to simplify the hash.
3. `find_alpha_inc()` starts with zero per-position increments and increases selected positions only when tuple uniqueness is lost after multiset canonicalization.
4. `find_good_asso_values()` prepares duplicate classes and associated-value search state, then either runs `find_asso_values()` once or explores multiple `(initial_value, jump)` combinations.
5. A final collision check recomputes hashes and aborts if any duplicate remains.
6. `sort()` orders the keyword list by `_hash_value`.
7. Unused `asso_values` are set to `max_hash_value + 1`, then unified values are propagated via `_alpha_unify`.

The associated-value search is the most involved phase:
- `prepare_asso_values()` builds `_selchars`, removes duplicate representatives from the main list, counts per-character occurrences, sizes the search space, and allocates a sparse collision detector.
- `compute_partition()` groups keywords by currently undetermined selected characters using a hash map.
- `find_asso_values()` plans a reverse sequence of `Step` objects that progressively determine characters whose values must be fixed together, then iterates candidate assignments until each step becomes collision-free.
- If a deterministic jump-based search exhausts its power-of-two search space, the step's local search space is doubled instead of backtracking.

## Dependencies
- Standard C/C++ utilities: `stdlib`, `string.h`, `time.h`, `math.h`, `limits.h`.
- GNU/gnulib containers and maps: `gl_map.hh`, `gl_hash_map.h`, `arraylist.h`.
- Project helpers: `options.h`, `hash-table.h`, `bool-array.h`, `keyword-list.h`, `positions.h`.
- Randomness via `rand()`/`srand(time(0))` when `RANDOM` or zero jump is selected.

## Integration points
- Heavily parameterized by the global `option` object:
  - flags like `SEVENBIT`, `UPPERLOWER`, `POSITIONS`, `DUP`, `NOLENGTH`, `RANDOM`, `DEBUG`
  - tunables like jump, initial associated value, iteration count, and size multiple.
- Produces the exact fields consumed by `Output`: `_head`, `_key_positions`, `_alpha_inc`, `_alpha_size`, `_asso_values`, `_total_duplicates`, and final `_hash_value` ordering.
- Relies on `KeywordExt` methods to materialize `_selchars` from positions/unification mappings and on list utilities such as `copy_list`, `delete_list`, and `mergesort_list`.

## Risks
- The algorithm is complex and stateful, with many raw allocations and manual lifecycle steps; leaks or stale pointers would be easy to introduce in edits.
- Several failure modes terminate the process immediately with diagnostics, including empty keywords, non-ASCII data under `--seven-bit`, unresolved duplicates without `-D`, and any final unexpected collision.
- Randomized search paths make reproducibility sensitive to `RANDOM`, zero-jump behavior, and wall-clock seeding.
- `find_good_asso_values()` appears to track `best_initial_asso_value` and `best_jump` but never updates them from winning iterations, so the installed best metadata may not match the best `asso_values` found.
- Performance depends on heuristic choices in partition ordering and step construction; pathological inputs may still force large search spaces or repeated search-space doubling.

## Test/build signals
- This file implies the strongest algorithmic test surface in the subset:
  - empty keyword rejection,
  - `--seven-bit` enforcement,
  - explicit vs computed `-k` positions,
  - case-insensitive search through `_alpha_unify`,
  - duplicate handling with and without `-D`,
  - randomized vs deterministic associated-value generation,
  - multiple-iteration optimization,
  - final collision freedom and stable sort by `_hash_value`.
- Build signals include conditional dynamic-array macros, gnulib map integration, and dependence on list/hash helper APIs not defined here.
