# Research: sources/llvm-project/clang-tools-extra/unittests/clang-tidy/ClangTidyDiagnosticConsumerTest.cpp

## Purpose

This file tests clang-tidy diagnostic collection behavior. It verifies diagnostic ordering, source range highlighting, and filtering of invalid source ranges in collected `ClangTidyError` objects.

## Important APIs and Data Structures

- `TestCheck` emits one constructor diagnostic without a location and two variable diagnostics intentionally in source-order-reversed order.
- `HighlightTestCheck` emits a diagnostic with a valid variable source range.
- `InvalidRangeTestCheck` emits diagnostics with valid and invalid `SourceRange` combinations.
- `runCheckOnCode` executes each local check and optionally returns collected `ClangTidyError` values.

## Control Flow

Each test runs a local check over a tiny snippet. `SortsErrors` confirms no-location diagnostics and source-ordered diagnostics are stored in the expected order. `HandlesSourceRangeHighlight` checks file offset and highlight length for `int abc;`. `InvalidSourceLocationRangesIgnored` confirms invalid range endpoints do not create highlight ranges while a valid-to-valid range does.

## Dependencies

The file includes `ClangTidy.h`, `ClangTidyTest.h`, and GoogleTest. It depends on AST matchers through the test harness and on `ClangTidyDiagnosticConsumer`'s conversion from Clang diagnostics into tooling diagnostics.

## Integration Points

The behavior tested here affects every clang-tidy check that emits diagnostics and fix-it/highlight ranges. It is also a direct validation of the shared test harness's ability to collect `ClangTidyError` objects.

## Risks

Diagnostic ordering and range lengths are sensitive to source manager offsets and sorting policy. Changes to how invalid ranges are represented or filtered could change expectations for checks that currently rely on omitted invalid ranges.

## Test and Build Signals

The file contributes three `TEST(ClangTidyDiagnosticConsumer, ...)` cases to `ClangTidyTests`. Passing tests signal stable diagnostic ordering and range handling.
