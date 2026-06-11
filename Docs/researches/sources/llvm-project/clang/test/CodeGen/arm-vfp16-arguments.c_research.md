# Research: sources/llvm-project/clang/test/CodeGen/arm-vfp16-arguments.c

Source group: `group-005749-4af066952a2d`
Grouped report: `Docs/researches/groups/group-005749-4af066952a2d_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-vfp16-arguments.c`
Purpose: ABI test for FP16 NEON vector arguments/returns across soft-float, hard-float without `+fullfp16`, and hard-float with `+fullfp16`. `st4`/`ld4`, `st8`/`ld8`, and `test_hfa`/`test_ret_hfa` show how the same source types are coerced to integer vectors in storage-only mode but become true `<half>` vectors and HFA/HVA-like aggregates when full FP16 is enabled.

Dependencies/integration: uses manual `neon_vector_type` typedefs rather than headers. Study note: the main risk area is ABI signature drift between storage-only `__fp16` and full-FP16 calling conventions; this test locks down both parameter CC (`arm_aapcs_vfpcc`) and type coercion.
