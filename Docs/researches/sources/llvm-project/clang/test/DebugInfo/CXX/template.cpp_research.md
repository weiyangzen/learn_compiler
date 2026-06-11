# Research: sources/llvm-project/clang/test/DebugInfo/CXX/template.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/template.cpp`
Large template debug-info suite for type, value, member-pointer, function-pointer, parameter-pack, class-NTTP, inline-namespace, reference-NTTP, default-argument, and raw-function-qualifier cases. It heavily exercises `DITemplateTypeParameter`, `DITemplateValueParameter`, parameter packs, member-pointer encoding, and pretty names; the main study note is that each declaration (`tci`, `tcn`, `nn`, `ClassTemplateArgObj`, namespace-specific instantiations) isolates a distinct template-argument encoding path.
