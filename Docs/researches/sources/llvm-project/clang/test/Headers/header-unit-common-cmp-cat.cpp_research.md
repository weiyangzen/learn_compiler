# Research: sources/llvm-project/clang/test/Headers/header-unit-common-cmp-cat.cpp

Source group: `group-005825-171d2fe05841`
Grouped report: `Docs/researches/groups/group-005825-171d2fe05841_research.md`

## `sources/llvm-project/clang/test/Headers/header-unit-common-cmp-cat.cpp`
- Purpose: Header-unit regression around `<compare>` and `std::__detail::__common_cmp_cat` when one imported unit also overloads `operator|`.
- Notes: The setup checks that importing two header units does not break common comparison category machinery or ODR handling in the global module fragment.
