# Research: sources/llvm-project/libcxx/test/support/concat_macros.h

## Purpose
Builds assertion-message concatenation helpers for tests, especially C++20 formatting and assertion macros that need lazy, streamable diagnostics across character encodings.

## Important APIs/data structures
Unicode helpers classify surrogate and scalar values. `test_transcode` overloads convert UTF-8, UTF-16, UTF-32, and matching-width `wchar_t` ranges to narrow output. `test_encode` emits UTF-8 bytes. Concepts `test_streamable`, `test_convertable_range`, and `test_can_concat` choose message construction. `test_concat_message` returns a concatenated string or a fallback. `TEST_WRITE_CONCATENATED` lazily writes via `test_eprintf`.

## Control flow
For C++20 with localization, each argument is either streamed directly or converted from a range. UTF-16 transcoding handles unpaired surrogates by writing the replacement character. Older standards use a stringized fallback macro.

## Dependencies
Uses `assert_macros.h`, `test_macros.h`, `<algorithm>`, `<cstdio>`, `<string>`, `<source_location>`, and, when localization is enabled, concepts, iterators, and string streams.

## Integration points
Used by assertion helpers to defer diagnostic construction until a failure path and to keep formatting tests from relying on direct wide-stream output.

## Risks
Only active in C++20 and later; older builds get less informative diagnostics. The conversion concept name is misspelled as `test_convertable_range`, so callers must use the existing spelling.

## Test/build signals
Compile-time concept selection is the main signal. Runtime failures would show malformed diagnostic text or incorrect replacement handling for invalid Unicode sequences.
