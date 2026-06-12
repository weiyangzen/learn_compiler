# Research: sources/llvm-project/flang/unittests/Evaluate/logical.cpp

## Purpose
This standalone test validates scalar logical value semantics for all supported Fortran logical kind sizes.

## Important APIs/Data Structures
- `Type<TypeCategory::Logical, KIND>` describes a logical intrinsic type.
- `Scalar<Type>` stores the logical value and exposes `bits`.
- Logical operations under test include `IsTrue()`, `NOT()`, `AND()`, `OR()`, `EQV()`, and `NEQV()`.
- `IsSpecificIntrinsicType<Type>` verifies the type trait for each kind.

## Control Flow
The templated `testKind<KIND>()` checks type metadata, bit width, default false construction, true/false construction, and truth tables for all logical operators. `main()` runs it for kinds 1, 2, 4, and 8, then completes through the shared test harness.

## Dependencies
The file includes `flang/Evaluate/type.h`, `flang/Testing/testing.h`, and `<cstdio>`. It does not require parser or runtime support.

## Integration Points
Logical scalar evaluation is used by constant folding, semantic expression checks, and intrinsic evaluation. These checks ensure kind-parametric logical values have stable truth semantics.

## Risks
The test focuses on truth values rather than raw storage representation, so it does not validate all possible noncanonical bit patterns. It assumes the supported logical kind set remains 1, 2, 4, and 8.

## Test/Build Signals
Registered as the `logical` nongtest target. Passing confirms logical kind metadata and basic operations across supported sizes.
