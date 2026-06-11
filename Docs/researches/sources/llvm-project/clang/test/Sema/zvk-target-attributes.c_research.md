# Research: sources/llvm-project/clang/test/Sema/zvk-target-attributes.c

Source group: `group-006061-fedbe540761f`
Grouped report: `Docs/researches/groups/group-006061-fedbe540761f_research.md`

## `sources/llvm-project/clang/test/Sema/zvk-target-attributes.c`
Positive test that function-level `target("arch=...")` attributes can enable RVV/Zvk features locally. `test_zvk_features` uses `arch=+zvl128b`, and `testcase1-4` show that higher-level extension sets (`+zvkn`, `+zvknc`, `+zvkned`, `+zvkng`) satisfy the same AES builtin wrapper.
