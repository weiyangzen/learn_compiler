# Research: sources/llvm-project/clang/test/Index/complete-preamble.cpp

Source group: `group-005829-6ad39068cf29`
Grouped report: `Docs/researches/groups/group-005829-6ad39068cf29_research.md`

## `sources/llvm-project/clang/test/Index/complete-preamble.cpp`
Purpose: timing/order regression for preamble creation during editing-based completion. Integration: `LIBCLANG_TIMING=1` plus `CINDEXTEST_CREATE_PREAMBLE_ON_FIRST_PARSE` checks whether parsing, precompiling preamble, and reparsing happen in the expected order while still exposing `std::wibble`.
