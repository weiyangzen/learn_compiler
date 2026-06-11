# Research: sources/llvm-project/clang/test/CIR/CodeGen/non-odr-use-const-bool.cpp

Source group: `group-005060-81757c8df134`
Grouped report: `Docs/researches/groups/group-005060-81757c8df134_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/non-odr-use-const-bool.cpp`
Purpose: ensures a `static const bool` used in expression contexts is constant-folded instead of forcing storage/ODR use.  
Important symbols/configuration: `Foo::flag`, `pass_to_call`, `use_in_if`, `short_circuit`; CIR checks for `cir.const #true` in call/if/ternary contexts.  
Dependencies/integration role: validates the frontend-to-CIR constant-expression path for class static integral members.  
Risks/study notes: if storage were emitted or a load introduced, this would become an ODR-use regression rather than a pure constant-folding case.
