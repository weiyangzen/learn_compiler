# Research: sources/llvm-project/clang/test/OpenMP/split_counts_constexpr.cpp

Source group: `group-005916-364459b1abe1`
Grouped report: `Docs/researches/groups/group-005916-364459b1abe1_research.md`

## `sources/llvm-project/clang/test/OpenMP/split_counts_constexpr.cpp`
Verifies that local `static constexpr` integers are accepted as `counts` operands and folded into IR partition bounds. `from_constexpr` uses `C0 = 4`, and the checks confirm the first partition ends at 4 and the second covers the remainder to 10. Dependencies are C++ constant-evaluation and split-count semantic validation. Risk is misclassifying constexpr locals as non-ICEs or losing constant folding in codegen.
