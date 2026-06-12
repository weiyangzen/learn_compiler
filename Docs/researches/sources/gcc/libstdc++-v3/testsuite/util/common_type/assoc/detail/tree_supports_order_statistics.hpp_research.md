# Research: sources/gcc/libstdc++-v3/testsuite/util/common_type/assoc/detail/tree_supports_order_statistics.hpp

## Purpose
This trait detects whether a PBDS tree container uses `tree_order_statistics_node_update`.

## Important APIs/Data Structures
- `tree_supports_order_statistics<Tree_Cntnr>::value`.
- It compares `Tree_Cntnr::node_update` against the fully-instantiated `tree_order_statistics_node_update` type via `__gnu_pbds::detail::is_same`.

## Control Flow
- Entirely compile-time: `value` is an enum constant computed from a type comparison.

## Dependencies
- Includes `<ext/pb_ds/tree_policy.hpp>`.

## Integration Points
- Used by associative `ds_string_form` to add `ost_` to tree names and emit the correct node-update XML.

## Risks
- The trait requires the tested container to expose PBDS node iterator, comparator, and allocator typedefs exactly as expected.
- Equivalent-but-differently-wrapped node-update types would not be recognized.

## Test/Build Signals
- No runtime logic.
- Mis-detection would show up as wrong names/descriptions for tree containers.
