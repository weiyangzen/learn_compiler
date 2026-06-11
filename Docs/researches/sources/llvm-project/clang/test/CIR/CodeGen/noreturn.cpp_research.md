# Research: sources/llvm-project/clang/test/CIR/CodeGen/noreturn.cpp

Source group: `group-005060-81757c8df134`
Grouped report: `Docs/researches/groups/group-005060-81757c8df134_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/noreturn.cpp`
Purpose: checks `noreturn` on function declarations and call sites in CIR and LLVM.  
Important symbols/configuration: GNU `__attribute((noreturn))` on `bar`, C++ `[[noreturn]]` on `foo`, and calls from `caller`/`caller2`; CIR emits `noreturn` in both function and `cir.call` attributes.  
Dependencies/integration role: ensures function-level semantic attributes are preserved through call lowering and do not get confused by unrelated trap intrinsics.  
Risks/study notes: small but ABI/control-flow relevant; missing call-site `noreturn` can affect later optimization and CFG assumptions.
