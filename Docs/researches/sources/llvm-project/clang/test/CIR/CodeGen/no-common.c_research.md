# Research: sources/llvm-project/clang/test/CIR/CodeGen/no-common.c

Source group: `group-005060-81757c8df134`
Grouped report: `Docs/researches/groups/group-005060-81757c8df134_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/no-common.c`
Purpose: tests CIR handling of tentative definitions and `common`/`nocommon` semantics across default, `-fno-common`, and `-fcommon`.  
Important symbols/configuration: globals `a`..`h`, function pointer global `ABC`, and attributes `common` / `nocommon`; CIR distinguishes `cir.global external` vs `cir.global common`.  
Dependencies/integration role: verifies linkage/storage-class decisions that affect object layout and symbol resolution, while comparing CIR, CIR→LLVM, and OGCG.  
Risks/study notes: the interesting edge is that CIR sometimes prints explicit zero initializers even when LLVM/OGCG textual forms differ slightly; tentative `const` objects and `common` on initialized vs uninitialized globals are the key cases.
