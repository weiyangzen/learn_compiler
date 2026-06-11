# Research: sources/llvm-project/clang/test/Sema/aarch64-sve-types.c

Source group: `group-006044-de2726807dbd`
Grouped report: `Docs/researches/groups/group-006044-de2726807dbd_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-sve-types.c`
- Purpose: verifies core SVE builtin types are sizeless and reject `sizeof` and `__alignof__`.
- Key symbols/config: covers `__SVInt*`, `__SVUint*`, `__SVFloat*`, `__SVBfloat16_t`, `__SVMfloat8_t`, and `__SVBool_t`; `RUN` enables `+sve,+bf16`.
- Integration role: fundamental type-system regression test for Clang’s SVE type model.
- Risks/study notes: even the “expected” alignments in the array predicates are irrelevant because the operators themselves must fail; good reference for which raw builtin type names exist.
