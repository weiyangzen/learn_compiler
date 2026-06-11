# Research: sources/llvm-project/clang/test/CIR/CodeGen/nofpclass.c

Source group: `group-005060-81757c8df134`
Grouped report: `Docs/researches/groups/group-005060-81757c8df134_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/nofpclass.c`
Purpose: checks propagation of `-menable-no-infs -menable-no-nans` into function parameter/result attributes.  
Important symbols/configuration: functions `identity`, `add`, `ret_complex`, `non_fp`; CIR uses `llvm.nofpclass = 519`, LLVM spells `nofpclass(nan inf)`.  
Dependencies/integration role: ties frontend floating-point mode flags to IR-level ABI-affecting argument/result attributes.  
Risks/study notes: the attribute should appear only on floating and complex-floating values, never on integer parameters like `non_fp`.
