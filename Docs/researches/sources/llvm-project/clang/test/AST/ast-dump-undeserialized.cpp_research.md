# Research: sources/llvm-project/clang/test/AST/ast-dump-undeserialized.cpp

Source group: `group-005031-4251dbe5ccfd`
Grouped report: `Docs/researches/groups/group-005031-4251dbe5ccfd_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-undeserialized.cpp`
Purpose: ensures chained-PCH AST dumping reports the translation unit as containing `<undeserialized declarations>`. There are no substantive source symbols; the file self-includes via `-chain-include` to force lazy deserialization state. Integration role: very narrow serialization-status regression guard.
