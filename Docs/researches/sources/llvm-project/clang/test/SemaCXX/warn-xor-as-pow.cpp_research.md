# Research: sources/llvm-project/clang/test/SemaCXX/warn-xor-as-pow.cpp

Source group: `group-006085-b95e6bbab439`
Grouped report: `Docs/researches/groups/group-006085-b95e6bbab439_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-xor-as-pow.cpp`
Heuristic diagnostic/fixit test for likely exponentiation mistakes written as `^`, especially `2 ^ n` and `10 ^ n`. It covers macros, alternate spellings (`xor`), binary/octal/hex literals, UDLs, C vs C++ parsing differences, and fixit selection (`1 << n`, `1eN`, or no fixit for very large exponents). Risk: this is intentionally heuristic, so the file also documents the sanctioned ways to silence it.
