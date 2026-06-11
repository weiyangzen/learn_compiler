# Research: sources/libabigail/include/abg-diff-utils.h

Source group: `group-004732-9d30ba02a72a`
Grouped report: `Docs/researches/groups/group-004732-9d30ba02a72a_research.md`

## `sources/libabigail/include/abg-diff-utils.h`
- Purpose: header-only core diff engine implementing Myers O(ND) edit-graph algorithm, including middle-snake search, SES/LCS computation, and edit-script representation.
- Important symbols:
  - `point`, `snake`: edit-graph primitives with forward/reverse traversal state.
  - `d_path_vec`: diagonal-indexed storage for furthest-reaching D-path endpoints; supports negative logical indices via `offset()`.
  - `insertion`, `deletion`, `edit_script`: SES data model.
  - `default_eq_functor`, `deep_ptr_eq_functor`: pluggable equality.
  - Templated algorithms: `end_of_fr_d_path_in_k`, `end_of_frr_d_path_in_k_plus_delta`, `compute_middle_snake`, `ses_len`, `compute_diff`.
- Dependencies: STL containers/streams/exceptions, `abg-fwd.h` for `ABG_ASSERT`, `shared_ptr`, `weak_ptr`.
- Integration role: reusable low-level differencing utility for libabigail comparisons; generic over random-access iterators, so it can diff IR nodes, pointers, strings, or symbols.
- Risks:
  - `d_path_vec::at(long long)` non-const uses unchecked `operator[]`; negative/out-of-range accesses rely on algorithm correctness.
  - Coordinate system is shifted to `(-1,-1)` rather than textbook `(0,0)`, easy to misuse when modifying code.
  - `point::operator<` / `>` require both coordinates to compare, not lexicographic order.
  - Recursive `compute_diff` can be hard to reason about for boundary cases and empty sequences.
- Study notes: start from `compute_diff(...)`, then `compute_middle_snake(...)`, then the forward/reverse D-path helpers. The comments are unusually dense and describe the paper-to-implementation mapping.
