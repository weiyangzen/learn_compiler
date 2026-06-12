# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/Matchers.h

## Purpose
This header provides generic gmock helpers shared by clangd unit tests. It defines conditional expectation support, a polymorphic subsequence matcher for vectors, and an expected-error assertion macro.

## Important APIs/Data Structures
- `EXPECT_IFF(condition, value, matcher)` applies `matcher` when the condition is true and `Not(matcher)` otherwise.
- `SubsequenceMatcher<T>` implements `MatcherInterface<const std::vector<T>&>` and checks ordered, non-contiguous matches.
- `PolySubsequenceMatcher<M...>` stores polymorphic matchers and converts them to typed vector matchers.
- `HasSubsequence(...)` constructs the polymorphic matcher.
- `EXPECT_ERROR(expectedValue)` verifies an `llvm::Expected<T>` is an error and consumes it.

## Control Flow
`SubsequenceMatcher::MatchAndExplain()` scans the candidate vector once, advancing through the expected matcher list when each matcher matches. On failure it prints the match progress and the first unmatched expected matcher. `PolySubsequenceMatcher` defers typing until gmock converts it for a specific vector element type.

## Dependencies
The header depends on `Protocol.h` and gmock. It assumes LLVM `Expected` and `consumeError()` are visible through included test translation units or transitive includes for `EXPECT_ERROR`.

## Integration Points
The helpers are meant for clangd tests that need readable assertions over ordered event streams, completion lists, diagnostics, or expected failure paths. `EXPECT_ERROR` centralizes safe handling of LLVM checked errors.

## Risks
- `EXPECT_ERROR` evaluates its argument once, but relies on macro hygiene and LLVM expected/error conventions.
- `HasSubsequence` stores matcher objects by tuple and requires each to be convertible to the eventual `Matcher<T>`.
- The matcher only supports `std::vector<T>` by design, not arbitrary ranges.

## Test/Build Signals
The header is validated indirectly by any clangd unittest that includes it. Build failures would reveal matcher template incompatibilities; assertion failures in consumers get detailed subsequence progress.
