# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/suspicious-enum-usage-strict.cpp

## Purpose
This fixture tests `bugprone-suspicious-enum-usage` with `StrictMode: true`. It verifies stricter diagnostics for enums that look like bitmasks but contain literals that are not powers of two.

## Important APIs/Data Structures
The file defines enums such as `A`, `X`, `PP`, anonymous enums, and `Days`. Their enumerator values mix powers of two, combined masks, ordinal values, and special cases.

## Control Flow
Functions `trigger` and `dont_trigger` use bitwise operations to establish whether an enum is used as a bitmask. `CHECK-NOTES` comments verify both warnings at enum declarations and notes at use sites.

## Dependencies
The RUN line invokes `%check_clang_tidy -std=c++17` with `bugprone-suspicious-enum-usage.StrictMode: true`.

## Integration Points
The fixture tests enum-literal classification, bitmask-use discovery, strict-mode policy, anonymous enum handling, and note emission from declaration diagnostics back to use expressions.

## Risks
Strict mode can over-warn on enums with intentionally mixed sentinel values or combined aliases. Source-line notes are brittle because use-site lines are referenced explicitly.

## Test/Build Signals
Passing means the checker reports suspicious bitmask-shaped enums in strict mode and leaves ordinary non-bitmask enum usage alone.
