# Research: sources/llvm-project/clang/lib/Basic/ParsedAttrInfo.cpp

Source group: `group-004851-6bf570b9bea2`
Grouped report: `Docs/researches/groups/group-004851-6bf570b9bea2_research.md`

## `sources/llvm-project/clang/lib/Basic/ParsedAttrInfo.cpp`
- Purpose: instantiates the plugin registry for `ParsedAttrInfo` and lazily materializes all registered attribute-plugin instances.
- Dependencies/integration: uses LLVM registry machinery so external plugins can extend parsed attribute handling without changing builtin tables. Risks/study notes: instances are process-global static state, so plugin lifetime/order is registry-driven and not per-`CompilerInstance`.
