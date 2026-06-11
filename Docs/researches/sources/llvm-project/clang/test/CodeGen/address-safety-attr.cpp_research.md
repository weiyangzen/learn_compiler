# Research: sources/llvm-project/clang/test/CodeGen/address-safety-attr.cpp

Source group: `group-005738-50db1d154e67`
Grouped report: `Docs/researches/groups/group-005738-50db1d154e67_research.md`

## `sources/llvm-project/clang/test/CodeGen/address-safety-attr.cpp`
Purpose: regression test for when Clang attaches `sanitize_address` IR attributes under `-fsanitize=address`, including interaction with declaration-vs-definition placement, templates, macros, globals, and ignorelists. Important symbols/config: `NoAddressSafety*`, `AddressSafetyOk`, `IgnorelistedFunction`, `Template*`, generated `__cxx_global_var_init*`, and FileCheck prefixes `WITHOUT/ASAN/BLFUNC/BLFILE`; integration is with ASan codegen attribute plumbing and ignorelist matching by function/file. Risks/study notes: easy place for regressions in attribute propagation across included files, macro expansions, template instantiations, and synthesized C++ global init/dtor helpers.
