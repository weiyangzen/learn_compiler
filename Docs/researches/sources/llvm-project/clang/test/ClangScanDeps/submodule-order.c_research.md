# Research: sources/llvm-project/clang/test/ClangScanDeps/submodule-order.c

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/submodule-order.c`
Checks deterministic ordering of submodule-derived `-fmodule-file` arguments regardless of include order in the TU. `tu.c` and `tu2.c` reverse includes of `Mod/SubMod1.h` and `Mod/SubMod2.h`; output JSON must be identical and keep `Indirect1` before `Indirect2`, guarding against hash/order instability.
