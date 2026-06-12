# Research: sources/llvm-project/libcxx/test/std/utilities/format/format.arguments/format.arg/visit.return_type.pass.cpp

## Purpose
This C++26 test verifies that `basic_format_arg::visit` preserves and returns the visitor's result type while visiting each supported argument alternative.

## Important APIs/Data Structures
The tested API is `basic_format_arg::visit`. Helpers parameterize the stored argument type, expected visited type, and visitor return type, using a flag to prove the visitor actually ran.

## Control Flow
The file builds one-argument stores for the same broad matrix as the value visitor test, invokes `.visit()` with lambdas returning a chosen result type, and checks both value visitation and returned result behavior. Handle-observed extension types and string-view normalization are included.

## Dependencies
It depends on `<format>`, `<algorithm>`, `<cassert>`, `<type_traits>`, and the same local helpers used by related format-argument tests: `constexpr_char_traits.h`, `make_string.h`, `min_allocator.h`, and `test_macros.h`.

## Integration Points
The test protects the C++26 member visitor's `decltype(auto)`-style behavior, which user code can depend on for transforming a `basic_format_arg` into arbitrary result types.

## Risks
Implementations can accidentally force a common return type, discard references, or return `void` incorrectly when adapting from older free-function visitor machinery. The broad argument matrix makes type-normalization regressions visible.

## Test/Build Signals
Success is clean C++26 execution with all visitor flags set and returned values matching expectations. The file is skipped before C++26 and for the GCC always-inline issue.
