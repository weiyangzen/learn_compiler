# Research: sources/llvm-project/clang/test/CodeGenCXX/virt-canonical-decl.cpp

Source group: `group-005796-cf5e6752faae`
Grouped report: `Docs/researches/groups/group-005796-cf5e6752faae_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/virt-canonical-decl.cpp`
This is a smoke test that virtual destructors on `Base` and derived `Foo` can be defined from canonical declarations without CodeGen issues. No FileCheck assertions are present; it mainly guards declaration/definition canonicalization.
