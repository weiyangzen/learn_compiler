# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/DecisionForestTests.cpp

## Purpose

This file tests generated decision-forest runtime evaluation with a small synthetic model. It verifies that numeric, floating-point, and categorical feature splits combine into the expected score.

## Important APIs and Data Structures

- `::ns1::ns2::test::Example` is the generated feature carrier.
- `::ns1::ns2::TestEnum` provides categorical values.
- `::ns1::ns2::test::Evaluate()` computes the model score for an `Example`.
- `decision_forest_model/CategoricalFeature.h` supports categorical split representation.

## Control Flow

The test mutates one `Example` object through three scenarios and checks exact floating-point results. Each scenario sets numeric, float, and categorical fields to trigger different paths through the generated forest.

## Dependencies

The file depends on generated/model test headers `DecisionForestRuntimeTest.h` and `decision_forest_model/CategoricalFeature.h`, plus gtest.

## Integration Points

This runtime is used by clangd's decision-forest ranking machinery when enabled. The test is a low-level signal that generated model code and categorical feature handling agree with expected tree semantics.

## Risks

Because this test asserts exact scores, changes to the fixture model or generated evaluation logic require coordinated updates. It does not test clangd completion ranking directly; it only validates the underlying generated runtime on a toy model.

## Test and Build Signals

Passing tests show generated decision-forest evaluation is linked and computes expected scores. Failures indicate a generated-code, categorical-feature, or runtime evaluation regression that may affect ranking models built on the same machinery.
