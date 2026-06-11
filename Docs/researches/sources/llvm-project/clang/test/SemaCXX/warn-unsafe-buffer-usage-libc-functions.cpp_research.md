# Research: sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-libc-functions.cpp

Source group: `group-006085-b95e6bbab439`
Grouped report: `Docs/researches/groups/group-006085-b95e6bbab439_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-libc-functions.cpp`
Lit regression for unsafe-buffer libc/format-call diagnostics in C++ and ObjC++, with `RUN` variants covering `-Wunsafe-buffer-usage`, narrower libc/format subflags, and `TEST_STD_NS` namespace qualification. Key scaffolding is a fake libc plus minimal `std::span`, `basic_string`, `basic_string_view`, and `addressof`; the test exercises builtin names, global/`std::` name matching, format-attribute propagation, `memset` special handling, pragma suppression, and “safe” counterexamples. Main study note: the file intentionally documents conservative behavior and known gaps via comments/FIXMEs, especially around `memset`, format precision, and size/pointer matching heuristics.
