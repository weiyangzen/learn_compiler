# Research: sources/llvm-project/clang/test/CodeGenCXX/ms-lookup-template-base-classes.cpp

Source group: `group-005791-4fdc352ebf46`
Grouped report: `Docs/researches/groups/group-005791-4fdc352ebf46_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/ms-lookup-template-base-classes.cpp`
Purpose: smoke test that dependent-base member lookup in MS compatibility mode does not crash codegen. Key symbols are `Base::b`, `Derived<Base>::d`, and `use()`. Dependencies/integration: frontend name lookup with dependent base classes under MS rules. Risks/study notes: no FileCheck because success is “compiles without crashing”.
