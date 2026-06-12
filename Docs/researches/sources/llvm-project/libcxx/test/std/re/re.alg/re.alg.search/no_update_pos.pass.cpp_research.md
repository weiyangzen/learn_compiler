# Research: sources/llvm-project/libcxx/test/std/re/re.alg/re.alg.search/no_update_pos.pass.cpp

## Purpose
Tests that iterating a `^a` regex over a multi-line string yields only the beginning-of-input match and does not keep updating search position to manufacture additional anchored matches.

## Important APIs/Data Structures
`std::regex`, `std::cregex_iterator`, `std::regex_search` through iterator increment, `match_results::str`, `position`, and `length` are the key APIs.

## Control Flow
`main` builds `std::cregex_iterator` over `aaa\naa`, checks the first match is the initial `a` at position zero, increments the iterator once, and asserts that it reaches the default end iterator.

## Dependencies
Includes <regex>, <cassert>, "test_macros.h". The test depends on regex iterator increment using the same search machinery as `regex_search`.

## Integration Points
This probes the boundary between `regex_iterator` and anchored search semantics. It verifies that iterator advancement does not reinterpret `^` as matching every restart position in non-multiline mode.

## Risks
Incorrect restart flags can produce duplicate or extra matches, especially around anchors and zero-length handling. Such bugs affect tokenization loops built on `regex_iterator`.

## Test/Build Signals
runtime libc++ `.pass.cpp` test using `assert` checks.
