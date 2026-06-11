# Research: sources/llvm-project/clang/test/Index/index-refs.cpp

Source group: `group-005830-76f4619c8f1c`
Grouped report: `Docs/researches/groups/group-005830-76f4619c8f1c_research.md`

## `sources/llvm-project/clang/test/Index/index-refs.cpp`
Dense reference-role fixture spanning namespaces, typedefs, enums, overloaded operators, using directives/declarations, partial specializations, default-argument references, designated initializers, field reads/writes, address-of function references, and enum use in initializers. Integration checks both that references are emitted and that duplicate references inside a single construct are suppressed where expected. Study note: this file is about reference classification (`read`, `write`, `addr`, `call`) as much as plain name lookup.
