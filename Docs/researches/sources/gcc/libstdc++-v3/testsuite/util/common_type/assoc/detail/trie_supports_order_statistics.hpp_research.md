# Research: sources/gcc/libstdc++-v3/testsuite/util/common_type/assoc/detail/trie_supports_order_statistics.hpp

## Purpose
This compile-time trait identifies PBDS trie containers that use `trie_order_statistics_node_update`.

## Important APIs/Data Structures
- `trie_supports_order_statistics<Tree_Cntnr>::value`.
- It compares `Tree_Cntnr::node_update` to the instantiated `trie_order_statistics_node_update` type using `is_same`.

## Control Flow
- Pure type-trait evaluation with no runtime behavior.

## Dependencies
- Includes `<ext/pb_ds/trie_policy.hpp>`.

## Integration Points
- Used by trie string-formatting helpers to reflect order-statistics support in names and XML descriptions.

## Risks
- It depends on the exact node-update type identity, not semantic compatibility.

## Test/Build Signals
- No direct tests.
- Incorrect container labeling is the main downstream signal.
