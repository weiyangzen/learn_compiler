# Research: sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-fixits-parm-span.cpp

Source group: `group-006084-f5455fd44930`
Grouped report: `Docs/researches/groups/group-006084-f5455fd44930_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-fixits-parm-span.cpp`
Purpose: comprehensive parameter-to-`std::span` fix-it suite for declarations and definitions. Key coverage: single/multiple parameters, const pointees, macros in function names/types, specifier variants (`using`, `typedef`, `class`, `decltype`, cv-qualified pointers), decayed arrays, static/inline decl-specifier preservation, unnamed types, and cross-file prototype rewriting via the companion header. Integration role is the canonical spec for function parameter hardening plus synthesized wrapper overloads. Risks/study notes: unsupported complex declarators and some unnamed/anonymous type corners are called out explicitly.
