# Research: sources/llvm-project/clang/test/CodeGen/arm-v8.2a-neon-intrinsics-generic.c

Source group: `group-005749-4af066952a2d`
Grouped report: `Docs/researches/groups/group-005749-4af066952a2d_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-v8.2a-neon-intrinsics-generic.c`
Purpose: tests ARMv8.2-A generic NEON FP16 intrinsics in two ABI modes: storage-only half without `+fullfp16`, and first-class `<half>` vectors with `+fullfp16`. Functions like `test_vbsl_f16`, `test_vzip*_f16`, `test_vuzp*_f16`, `test_vtrn*_f16`, `test_vdup*`, `test_vext*`, and `test_vrev64*` show how the same source API changes signature/coercion strategy across those modes.

Dependencies/integration: depends on `<arm_neon.h>`, `arm-registered-target`, and `opt -passes=sroa`; it also checks alias-scope metadata created for aggregate-return zip/unzip/transpose helpers. Study note: this file is mainly about ABI/type-lowering, not math semantics; the interesting risk is silent signature drift between FP16 storage-only and full-FP16 models.
