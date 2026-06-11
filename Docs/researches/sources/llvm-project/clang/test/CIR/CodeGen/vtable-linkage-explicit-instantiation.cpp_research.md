# Research: sources/llvm-project/clang/test/CIR/CodeGen/vtable-linkage-explicit-instantiation.cpp

Source group: `group-005064-2ce078f64c9a`
Grouped report: `Docs/researches/groups/group-005064-2ce078f64c9a_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/vtable-linkage-explicit-instantiation.cpp`
Purpose: validates vtable linkage decisions for templates with `extern template` declarations.

Important symbols/configuration: templates `Base<T>` and `KeyBase<T>`, explicit `extern template class Base<int>;` and `extern template class KeyBase<int>;`, plus `use`, `make_base`, and `use_key`. Checks assert external CIR/LLVM/OGCG vtable globals for both `_ZTV4BaseIiE` and `_ZTV7KeyBaseIiE`, and that `use` still performs virtual dispatch through the vtable helpers.

Dependencies/integration role: this is a template-instantiation/linkage policy test, not a vtable-layout test. It ensures CIR respects external instantiation boundaries while still lowering virtual use sites correctly.

Risks: `make_base()` deliberately constructs `Base<int>` in this TU, so the comments matter: emission pressure from construction must not override the `extern template` linkage choice recorded here. Key-function logic for `KeyBase<int>` is another sensitive point because the destructor is templated and out-of-line.

Study notes: the contrast between `Base` “no key function” and `KeyBase` “out-of-line virtual destructor key function” is the main teaching value. Both still resolve to external vtable linkage in this TU, but for different visible reasons.
