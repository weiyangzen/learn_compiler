# Research: sources/gcc/libstdc++-v3/testsuite/util/regression/trait/assoc/node_update_trait.hpp

## Purpose
Encodes which associative container categories support order statistics and prefix search, based on PBDS container tags and helper traits.

## Important APIs/Data Structures
- Primary template `regression_test_node_update_traits<Cntnr, Tag>` sets both `order_statistics` and `prefix_search` to `false`.
- Specializations for `pat_trie_tag`, `rb_tree_tag`, `splay_tree_tag`, and `ov_tree_tag` query helper traits such as `trie_supports_order_statistics`, `trie_supports_prefix_search`, and `tree_supports_order_statistics`.

## Control Flow
- Pure compile-time dispatch by container category.
- The selected specialization exposes boolean enum constants consumed elsewhere.

## Dependencies
- `ext/pb_ds/assoc_container.hpp`.
- `common_type/assoc/detail/tree_supports_order_statistics.hpp`.
- `common_type/assoc/detail/trie_supports_order_statistics.hpp`.
- `common_type/assoc/detail/trie_supports_prefix_search.hpp`.

## Integration Points
- Feeds capability flags into `regression_test_traits` so the random-regression harness can enable or skip node-update-specific checks.
- Separates trie prefix-search support from tree order-statistics support in a single trait interface.

## Risks
- Only a subset of container categories are specialized; unsupported categories fall back to all-false even if they acquire new capabilities later.
- The trait mirrors helper-trait correctness; if those helpers lie, downstream tests will mis-gate behavior.

## Test/Build Signals
- Compile-time only.
- Downstream tests become the effective validation layer by attempting order-statistics or prefix-search operations only when these flags are true.
