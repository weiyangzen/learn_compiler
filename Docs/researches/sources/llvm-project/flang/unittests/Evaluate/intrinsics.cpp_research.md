# Research: sources/llvm-project/flang/unittests/Evaluate/intrinsics.cpp

## Purpose
This standalone test exercises Flang intrinsic procedure resolution, keyword matching, rank/type result inference, and selected extension intrinsic handling.

## Important APIs/Data Structures
- `IntrinsicProcTable::Configure()` builds the intrinsic table from default kind settings.
- `CallCharacteristics`, `ActualArguments`, `SpecificCall`, and `FoldingContext` participate in probing calls.
- `CookedStrings` locally constructs `parser::CharBlock` values and contextual message sources for intrinsic names and keywords.
- `TestCall` is a fluent helper that pushes positional or named arguments and checks the resolved result.
- `Constant`, `Scalar`, `Type`, and `DynamicType` model argument and result types.

## Control Flow
`TestIntrinsics()` initializes default kinds and dumps the intrinsic table. It then creates many `TestCall` instances for valid and invalid calls: bad names, keyword errors, too few/many arguments, duplicate arguments, generic overloads such as `abs`, min/max extension forms, elemental/rank behavior, and procedure-result type checks. `DoCall()` marshals strings, builds a folding context, probes the table, and verifies success or expected fatal diagnostics.

## Dependencies
The file uses Evaluate intrinsic, expression, target, and tools headers plus parser provenance/message infrastructure and LLVM output. It is a nongtest program using `flang/Testing/testing.h`.

## Integration Points
Intrinsic resolution is central to semantic analysis and constant folding. This test protects the contract between argument expression construction, parser keyword provenance, intrinsic metadata, and diagnostic emission.

## Risks
The test is coupled to exact intrinsic-table behavior and default kind assumptions. Because it prints the table and messages, diagnostic or dump format changes can affect output expectations in surrounding test infrastructure.

## Test/Build Signals
The `intrinsics` target is built by `Evaluate/CMakeLists.txt`. Passing confirms a broad sample of generic intrinsic resolution and error handling.
