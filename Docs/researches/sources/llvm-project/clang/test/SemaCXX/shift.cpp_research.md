# Research: sources/llvm-project/clang/test/SemaCXX/shift.cpp

Source group: `group-006076-001b9188e3a2`
Grouped report: `Docs/researches/groups/group-006076-001b9188e3a2_research.md`

## `sources/llvm-project/clang/test/SemaCXX/shift.cpp`
Warns on invalid or suspicious shift expressions: negative counts, counts beyond width, sign-bit-setting shifts, shifting negative signed values, and vector shift shape mismatches. Important symbols are `WORD_BIT`, `test`, `test_shift_too_much`, and vector types `vec16` / `vec8`. Integration role is arithmetic warning diagnostics with C++17 vs C++2a differences for signed left shift; risk is target-width dependence, mostly normalized here via `CHAR_BIT` and `sizeof(int)`.
