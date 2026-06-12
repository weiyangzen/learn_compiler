# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/decision_forest_model/features.json

## Purpose
This JSON fixture describes the feature schema for a small decision-forest model used in clangd unit tests. It defines numeric and categorical feature metadata consumed by model-code generation or model-loading tests.

## Important APIs/data structures
The top-level value is an array of feature objects. `ANumber` and `AFloat` are `NUMBER` features. `ACategorical` is an `ENUM` feature with C++ type `ns1::ns2::TestEnum` and required header `decision_forest_model/CategoricalFeature.h`.

## Control flow
There is no runtime control flow in the fixture. Consumers read the array, bind each feature by name and kind, and use type/header metadata for enum features.

## Dependencies
The categorical feature depends on `CategoricalFeature.h` for the declared enum. The feature names are also coupled to `forest.json`, whose tree nodes refer to `ANumber`, `AFloat`, and `ACategorical`.

## Integration points
This file integrates the generated decision-forest model with C++ declarations by giving feature names, kinds, and include requirements. It is the schema side of the adjacent forest fixture.

## Risks
Feature name mismatches with `forest.json`, invalid kind strings, or stale enum type/header metadata would make generated tests fail or produce invalid generated code. The fixture is also sensitive to JSON shape expected by the generator.

## Test/build signals
Validation is indirect through tests that load or generate code from the decision-forest fixtures. Successful parsing and code generation indicate this schema still matches the forest and enum header.
