# Research: sources/llvm-project/clang/test/CodeGen/invalid_global_asm.c

Source group: `group-005768-7765d6e6a3cd`
Grouped report: `Docs/researches/groups/group-005768-7765d6e6a3cd_research.md`

## `sources/llvm-project/clang/test/CodeGen/invalid_global_asm.c`
Purpose: negative diagnostic test for invalid global asm on ARM/ThinLTO paths. The module-level `__asm__(".Lfoo: movw r2, #:lower16:.Lbar - .Lfoo");` requires Armv6T2 and should fail cleanly once, including via driver invocation. Dependencies are ARM target registration, object emission, LTO, and driver path. Integration role: checks whole-pipeline diagnostic fidelity for target-invalid global asm. Risk: duplicate diagnostics or driver/cc1 mismatches are explicitly guarded against.
