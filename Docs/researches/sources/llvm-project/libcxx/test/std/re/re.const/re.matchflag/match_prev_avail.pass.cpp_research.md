# Research: sources/llvm-project/libcxx/test/std/re/re.const/re.matchflag/match_prev_avail.pass.cpp

## Purpose
Tests `match_prev_avail`, which tells the regex engine that `--first` is valid and that `match_not_bol` and `match_not_bow` should be ignored.

## Important APIs/Data Structures
`std::regex_match`, `std::regex_search`, `std::regex`, iterator-range overloads, `std::string::iterator`, `match_not_bol`, `match_not_bow`, and `match_prev_avail` are the important APIs.

## Control Flow
`main` first searches in a character buffer starting after a newline and checks that `match_prev_avail` restores `^` and word-boundary behavior even when the not-beginning flags are also set. It then reproduces PR42199 with a string subrange starting after a leading space and compares searches with and without the flag combination.

## Dependencies
Includes <regex>, <cassert>, <string>. It depends on iterator-range overloads rather than null-terminated string overloads for the subrange cases.

## Integration Points
This bridges public match flags with the internal previous-character lookup used by anchors and word-boundary assertions. It is important for regex algorithms over slices of larger buffers.

## Risks
Incorrect precedence among flags can break subrange scanning. Reading before `first` when `match_prev_avail` is absent is a safety bug; ignoring it when present is a conformance bug.

## Test/Build Signals
runtime libc++ `.pass.cpp` test using `assert` checks.
