# Research: sources/llvm-project/clang/test/CIR/CodeGen/no-prototype.c

Source group: `group-005060-81757c8df134`
Grouped report: `Docs/researches/groups/group-005060-81757c8df134_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/no-prototype.c`
Purpose: broad coverage for K&R/no-prototype C functions, including correct and incorrect calls, declaration/definition order, and missing definitions.  
Important symbols/configuration: `noProto0`..`noProto5`; CIR distinguishes direct calls to known definitions from indirect-style calls via `cir.get_global` plus bitcasts to synthesized callable types.  
Dependencies/integration role: validates CIR’s model for historical C calling semantics where the frontend may only know a no-proto declaration at call time and must later reconcile it with a typed definition.  
Risks/study notes: this file explicitly permits undefined-behavior calls to compile; the tricky area is preserving enough type information for later replacement while still allowing variadic/no-proto call formation.
