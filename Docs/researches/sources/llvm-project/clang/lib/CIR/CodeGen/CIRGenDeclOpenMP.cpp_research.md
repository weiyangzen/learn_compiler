# Research: sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenDeclOpenMP.cpp

Source group: `group-004859-1d8baf40a45e`
Grouped report: `Docs/researches/groups/group-004859-1d8baf40a45e_research.md`

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenDeclOpenMP.cpp`
Purpose: placeholder OpenMP declaration emission hooks.

- Important symbols: `emitOMPThreadPrivateDecl`, `emitOMPGroupPrivateDecl`, `emitOMPCapturedExpr`, `emitOMPAllocateDecl`, `emitOMPDeclareReduction`, `emitOMPDeclareMapper`, `emitOMPRequiresDecl` in both module and function forms.
- Current behavior: every entry point emits `errorNYI(...)`; no CIR OpenMP declaration lowering is implemented here yet.
- Dependencies: OpenMP AST decl classes only.
- Integration role: exists so generic `emitDecl` dispatch can compile and explicitly reject unsupported OpenMP declaration forms.
- Risks: repository users may assume OpenMP parsing works further than it does; all declaration-side lowering is stubbed.
- Study notes: there is no real implementation to trace here; the main value is knowing which OpenMP decl categories CIRGen already recognizes syntactically.
