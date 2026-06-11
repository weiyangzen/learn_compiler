# Research: sources/llvm-project/clang/test/AST/ast-dump-openmp-begin-declare-variant_2.c

Source group: `group-005018-3e5835c8c185`
Grouped report: `Docs/researches/groups/group-005018-3e5835c8c185_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-begin-declare-variant_2.c`
- **Purpose:** Covers coexistence of multiple variant traits on the same logical function family: `device={kind(cpu)}` plus vendor-scored implementation traits.
- **Important symbols/config:** Implicit base `also_before` accumulates two `OMPDeclareVariantAttr`s, one pointing to `also_before[device={kind(cpu)}]` and one to `also_before[implementation={vendor(llvm)}]`; `also_after` gets a scored llvm vendor variant.
- **Dependencies/integration:** Exercises OpenMP scoring syntax and multi-attribute attachment on one base declaration.
- **Risks/study notes:** Study attr ordering and call lowering: `also_after()` dispatches to the llvm-scored variant, while `also_before()` dispatches to the CPU-kind variant in this setup.
