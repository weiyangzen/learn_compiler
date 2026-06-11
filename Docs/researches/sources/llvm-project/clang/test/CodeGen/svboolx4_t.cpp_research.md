# Research: sources/llvm-project/clang/test/CodeGen/svboolx4_t.cpp

Source group: `group-005775-682b8a5fba0b`
Grouped report: `Docs/researches/groups/group-005775-682b8a5fba0b_research.md`

## `sources/llvm-project/clang/test/CodeGen/svboolx4_t.cpp`
Purpose: same ABI coverage as the x2 test, but for `__clang_svboolx4_t` as a four-element scalable predicate aggregate. `foo3` is the most informative path because it stores the incoming tuple, re-extracts four elements, and passes them to `bar2`. Risk is multi-register aggregate expansion becoming inconsistent between caller and callee.
