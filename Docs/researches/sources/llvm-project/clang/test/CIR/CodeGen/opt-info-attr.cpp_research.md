# Research: sources/llvm-project/clang/test/CIR/CodeGen/opt-info-attr.cpp

Source group: `group-005060-81757c8df134`
Grouped report: `Docs/researches/groups/group-005060-81757c8df134_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/opt-info-attr.cpp`
Purpose: verifies module-level CIR optimization metadata reflects frontend optimization mode.  
Important symbols/configuration: runs at `-O0/-O1/-O2/-O3/-Os/-Oz`; expected module attribute is `cir.opt_info<level=..., size=...>`, absent at `-O0`.  
Dependencies/integration role: this is CIR-only module metadata plumbing, not function codegen.  
Risks/study notes: the important mapping is `Os/Oz` both using level 2 with different `size` values.
