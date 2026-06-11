# Research: sources/llvm-project/clang/test/Parser/cxx11-stmt-attributes.cpp

Source group: `group-006020-242bef7ac6f4`
Grouped report: `Docs/researches/groups/group-006020-242bef7ac6f4_research.md`

## `sources/llvm-project/clang/test/Parser/cxx11-stmt-attributes.cpp`
- Purpose: statement-attribute parsing across all major statement forms, with unknown-attribute warnings and invalid standard-attribute errors.
- Key items: `foo(int i)`, many `[[unknown_attribute]]` placements, `alignas(8);`, `[[carries_dependency]]` misuse, pragma-after-attribute tail case.
- Role / risks / notes: key reference for statement appertainment rules and recovery when attributes precede pragmas or invalid statements.
