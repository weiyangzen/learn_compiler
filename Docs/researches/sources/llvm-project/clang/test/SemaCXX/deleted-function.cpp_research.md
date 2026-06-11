# Research: sources/llvm-project/clang/test/SemaCXX/deleted-function.cpp

Source group: `group-006071-97f307cbe60b`
Grouped report: `Docs/researches/groups/group-006071-97f307cbe60b_research.md`

## `sources/llvm-project/clang/test/SemaCXX/deleted-function.cpp`
Purpose: core deleted-function semantics test: invalid deleted variables, first-declaration rule, overload resolution, deleted constructors/destructors/conversions, templates, and copy-list/direct-init paths. Key symbols are `fn*`, `WithDel`, `DelDtor`, `DelCtor`, and `DelCtorTemplate`; exceptions are enabled to cover throw/catch destruction cases. Integration role: foundational regression net for deleted declarations and their diagnostics; risk is wide because deletion affects overload resolution, special-member synthesis, and initialization.
