# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/suspicious-memory-comparison.cpp

## Purpose
This C++ fixture validates `bugprone-suspicious-memory-comparison` for `std::memcmp` on class and struct objects. It detects comparisons that can observe padding bytes or non-object-value representation.

## Important APIs/Data Structures
The file defines `std::size_t`, `std::memcmp`, and many namespaces containing classes/structs: padded records, base-class padding, non-standard-layout classes, static members, conversion operators, empty members, `[[no_unique_address]]`, alignment-driven padding, and templates.

## Control Flow
Each namespace contains a `test` or template function calling `std::memcmp` on object pointers. Diagnostics are expected where record layout contains padding and suppressed where no padding or no concrete layout information is available.

## Dependencies
The RUN line uses `%check_clang_tidy` with `-- -target x86_64-unknown-unknown`, making 64-bit layout part of the test contract.

## Integration Points
The fixture tests C++ record-layout analysis, inheritance padding, empty-base/member handling, `no_unique_address`, templates, standard namespace function matching, and target data layout.

## Risks
Record-layout changes can produce diagnostic churn. Template behavior is sensitive because warnings should appear only when the instantiated type has known padding.

## Test/Build Signals
Passing means the checker emits warnings for padded object comparisons on x86_64 and suppresses no-padding, empty, or intentionally unsupported cases.
