# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2p3-intrinsics/acle_sve2p3_addqp.c

Source group: `group-005161-a656727fd17f`
Grouped report: `Docs/researches/groups/group-005161-a656727fd17f_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2p3-intrinsics/acle_sve2p3_addqp.c`
- Purpose: SVE2.3/SME2.3 CodeGen test for integer `svaddqp_*` intrinsics over signed and unsigned 8/16/32/64-bit lanes.
- Important symbols/config: `ATTR` follows the usual SME/SVE streaming compatibility rules; `SVE_ACLE_FUNC` handles overloaded forms. Unlike most neighboring tests, this file checks relatively raw IR with stack temporaries still present.
- Dependencies: `<arm_sve.h>`, AArch64 `+sve2p3`/`+sme2p3` runs, FileCheck for both C and C++, and assembly-only acceptance. There is no `opt` pass in the checked pipeline.
- Integration role: Confirms frontend lowering to `llvm.aarch64.sve.addqp.*` for each integer lane width. Signed and unsigned variants share the same IR element types per bit width.
- Risks: Because checks include `alloca`/`load`/`store` scaffolding and a plain `call` instead of the tail-call style used elsewhere, the test is more brittle to frontend IR-shape changes unrelated to builtin correctness.
- Study notes: The absence of floating variants and the preserved allocas suggest this file is aimed at validating the initial builtin-emission path for a newly added intrinsic family rather than normalized optimized IR.
