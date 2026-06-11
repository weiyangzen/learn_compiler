# Research: sources/llvm-project/clang/test/CIR/CodeGen/nonnull.c

Source group: `group-005060-81757c8df134`
Grouped report: `Docs/researches/groups/group-005060-81757c8df134_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/nonnull.c`
Purpose: verifies `nonnull` attributes on declarations become IR parameter attributes.  
Important symbols/configuration: `take_nonnull(int *p) __attribute__((nonnull(1)))` and function-level `__attribute__((nonnull))` on `take_all_nonnull`; CIR expects `{llvm.nonnull, llvm.noundef}`.  
Dependencies/integration role: checks source attributes survive into CIR and LLVM function signatures.  
Risks/study notes: pointer-only application matters; this is attribute propagation, not runtime checking.
