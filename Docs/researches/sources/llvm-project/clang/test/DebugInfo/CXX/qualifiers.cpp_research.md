# Research: sources/llvm-project/clang/test/DebugInfo/CXX/qualifiers.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/qualifiers.cpp`
Checks debug encoding of ref-qualified const member functions (`const &`, `const &&`) and ptr-to-member variables pointing at them. The key metadata are `DIFlagLValueReference`/`DIFlagRValueReference` on both `DISubprogram` and `DISubroutineType`; this catches qualifier loss in method and member-pointer type formation.
