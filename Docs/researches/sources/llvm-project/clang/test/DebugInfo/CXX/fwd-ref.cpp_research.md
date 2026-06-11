# Research: sources/llvm-project/clang/test/DebugInfo/CXX/fwd-ref.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/fwd-ref.cpp`
Purpose: ensures fully used record types `bar` and `baz` are emitted as complete definitions rather than forward declarations. Key symbols are constructors `baz(int)`, `bar(int)`, and `main`. Integration is basic type-completion under limited DI.
