# Research: sources/llvm-project/clang/test/SemaCXX/reserved-identifier.cpp

Source group: `group-006076-001b9188e3a2`
Grouped report: `Docs/researches/groups/group-006076-001b9188e3a2_research.md`

## `sources/llvm-project/clang/test/SemaCXX/reserved-identifier.cpp`
Warning test for `-Wreserved-identifier` across functions, variables, templates, concepts, namespaces, enums, literals, friends, and macros. The file intentionally samples nearly every declaration form, with notable exceptions like `void *_;` explicitly documented as skipped. Integration role is naming-policy diagnostics rather than core semantics; risk is breadth, since pretty much any declarator formatting change can affect emitted warnings.
