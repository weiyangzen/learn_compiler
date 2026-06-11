# Research: sources/llvm-project/clang/test/Sema/aarch64-sve-explicit-casts-fixed-size.c

Source group: `group-006044-de2726807dbd`
Grouped report: `Docs/researches/groups/group-006044-de2726807dbd_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-sve-explicit-casts-fixed-size.c`
- Purpose: validates explicit casts between sizeless SVE vectors and fixed-size SVE vectors created with `arm_sve_vector_bits`.
- Key symbols/config: multiple `RUN` lines vary `-mvscale-min/max`; `FIXED_ATTR` uses `__ARM_FEATURE_SVE_BITS`; macros generate cast functions between fixed and sizeless `svfloat*`/`svint*` types.
- Dependencies: `<arm_sve.h>`, `-flax-vector-conversions=none`, freestanding mode.
- Integration role: checks the frontend allows explicit VLST<->VLAT casts regardless of lane size, across several fixed vector lengths.
- Risks/study notes: explicit casts only; implicit-conversion policy is covered separately in lax-conversion tests.
