# Research: sources/llvm-project/clang/test/CIR/CodeGen/paren-init-list.cpp

Source group: `group-005060-81757c8df134`
Grouped report: `Docs/researches/groups/group-005060-81757c8df134_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/paren-init-list.cpp`
Purpose: covers C++20 parenthesized aggregate/list initialization in non-throwing cases, including copy-from-private-constant and normal cleanup for local objects with destructors.  
Important symbols/configuration: `CompleteS`, `HasDtor`, `Outer`; CIR uses private constant globals plus `cir.copy` for trivial constant aggregates, and direct field stores plus a normal cleanup calling `OuterD1Ev` for non-trivial locals.  
Dependencies/integration role: complements the EH variant by pinning the “happy path” and constant-materialization strategy.  
Risks/study notes: good contrast with `paren-init-list-eh.cpp`: here no nested EH cleanup is needed, but lifetime cleanup of the full object still must be emitted.
