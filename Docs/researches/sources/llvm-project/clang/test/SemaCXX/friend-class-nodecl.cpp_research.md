# Research: sources/llvm-project/clang/test/SemaCXX/friend-class-nodecl.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/friend-class-nodecl.cpp`
Purpose: checks AST printing behavior for friend class declarations, specifically that the friend tag does not become a member declaration of the enclosing class. Symbols/config: `class A { friend class B; };` with `ast-print` and `grep` RUN lines. Dependencies/integration: targets AST ownership/printing rather than ordinary diagnostics. Risks/study: important for decl-chain hygiene; friend declarations should grant access without injecting unrelated members into the class body.
