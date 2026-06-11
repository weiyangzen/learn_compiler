# Research: sources/llvm-project/clang/test/CIR/CodeGen/object-size-flex-array.c

Source group: `group-005060-81757c8df134`
Grouped report: `Docs/researches/groups/group-005060-81757c8df134_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/object-size-flex-array.c`
Purpose: checks lowering and constant folding of `__builtin_object_size` / `__builtin_dynamic_object_size` for flexible-array-like members under different `-fstrict-flex-arrays` levels.  
Important symbols/configuration: `foo_t`, `foo0_t`, `foo1_t`, `foo2_t`, `foofoo0_t`..`foofoo2_t`; CIR emits either `cir.objsize` or compile-time constants depending on strictness and array spelling.  
Dependencies/integration role: important frontend semantic test feeding into optimization/bounds reasoning, with parity checks against LLVM’s `llvm.objectsize` intrinsic.  
Risks/study notes: the strictness matrix is the key content: trailing `[0]`, `[1]`, `[2]`, and flexible `[]` are intentionally treated differently, and non-trailing zero/one-element members are separately pinned down.
