# Research: sources/llvm-project/clang/test/ExtractAPI/global_func_template_spec.cpp

Source group: `group-005821-fe87a50a23da`
Grouped report: `Docs/researches/groups/group-005821-fe87a50a23da_research.md`

## `sources/llvm-project/clang/test/ExtractAPI/global_func_template_spec.cpp`
Regression for a full specialization of a global function template. It expects the primary template as a `Function Template` plus `template<> void Foo<int>(int)` as `Function Template Specialization` with precise ID `c:@F@Foo<#I>#I#`; no explicit relationship edge is asserted between them. Risk: specialization naming/path reuse means UI-level disambiguation depends heavily on precise IDs.
