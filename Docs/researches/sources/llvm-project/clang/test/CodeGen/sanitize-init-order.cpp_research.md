# Research: sources/llvm-project/clang/test/CodeGen/sanitize-init-order.cpp

Source group: `group-005774-3bb178e3e5ce`
Grouped report: `Docs/researches/groups/group-005774-3bb178e3e5ce_research.md`

## `sources/llvm-project/clang/test/CodeGen/sanitize-init-order.cpp`
Purpose: verifies ASan dynamic initialization checking (`sanitize_address_dyninit`) is attached only to globals with nontrivial initialization, and that ignorelists can suppress it. Important symbols are `s1`, `s2`, `s3`, and `NS::array`; the key distinction is trivial POD/default constructor versus ctor/dtor-bearing types. Dependencies are ASan and ignorelist parsing; integration role is global-metadata correctness for init-order checking. Risk/study notes: over-marking trivial globals increases noise/cost, while under-marking nontrivial globals weakens init-order diagnostics.
