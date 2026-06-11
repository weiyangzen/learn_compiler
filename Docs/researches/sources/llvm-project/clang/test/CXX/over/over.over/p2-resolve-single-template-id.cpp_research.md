# Research: sources/llvm-project/clang/test/CXX/over/over.over/p2-resolve-single-template-id.cpp

Source group: `group-005097-a82a4b4e9050`
Grouped report: `Docs/researches/groups/group-005097-a82a4b4e9050_research.md`

## `sources/llvm-project/clang/test/CXX/over/over.over/p2-resolve-single-template-id.cpp`
Purpose: verifies when a template-id referring to overloaded functions should remain unresolved until overload resolution and when unresolved overloaded expressions are ill-formed in value contexts. It also has an extensive member-pointer/member-template diagnostic section. Integration/risk: guards against premature overload resolution and poor overload-name diagnostics.
