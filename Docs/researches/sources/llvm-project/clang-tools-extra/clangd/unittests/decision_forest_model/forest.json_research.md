# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/decision_forest_model/forest.json

## Purpose
This JSON fixture defines a two-tree decision forest used by clangd model-generation tests. It gives deterministic branch/boost behavior over the features declared in `features.json`.

## Important APIs/data structures
The top-level value is an array of tree roots. Internal nodes use `operation` values `if_greater` for numeric thresholds and `if_member` for categorical set membership. Leaf nodes use `operation: boost` with a numeric `score`. Branch nodes carry `feature`, `threshold` or `set`, `then`, and `else` fields.

## Control flow
At evaluation time, each tree traverses from root to leaf: compare `ANumber` against `200.0`; branch into an `AFloat > -1` test or an `ACategorical` membership test; the second tree tests `ACategorical` membership in `{A, B}`. Leaf boosts are summed by the model consumer.

## Dependencies
The feature names must match `features.json`. Categorical set entries `A`, `B`, and `C` must match `ns1::ns2::TestEnum` enumerators in `CategoricalFeature.h`.

## Integration points
The fixture is consumed together with `features.json` by tests of clangd's decision-forest model tooling. It provides branch coverage for numeric thresholds, enum membership, nested trees, positive boosts, and negative boosts.

## Risks
Changing branch order, scores, operation names, or set members changes expected generated model behavior. Invalid references to feature names or enum values would break generation or runtime evaluation tests.

## Test/build signals
There are no direct assertions in the JSON file. Passing decision-forest model unit tests indicate the forest parsed correctly and emitted/evaluated the expected branch structure.
