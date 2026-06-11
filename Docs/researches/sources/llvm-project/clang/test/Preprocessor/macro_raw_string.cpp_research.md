# Research: sources/llvm-project/clang/test/Preprocessor/macro_raw_string.cpp

Source group: `group-006027-01c34e4e47d1`
Grouped report: `Docs/researches/groups/group-006027-01c34e4e47d1_research.md`

## `sources/llvm-project/clang/test/Preprocessor/macro_raw_string.cpp`
Purpose: verifies raw string literals stringify correctly when passed through a macro in C++11. Important symbol is `FOO(str) foo(#str)`, invoked on a multi-line raw string `R"(foo ...)"`. Integration role: two-step `RUN:` first preprocesses to a temp file, then compiles it, so both textual output and validity are checked. Study note: this guards raw-string token preservation during stringization.
