# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sme-intrinsics/acle_sme_ld1.c

Source group: `group-005113-197c29512b35`
Grouped report: `Docs/researches/groups/group-005113-197c29512b35_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sme-intrinsics/acle_sme_ld1.c`
- Purpose: verifies horizontal and vertical ZA tile loads for element widths 8/16/32/64/128 bits.
- Important symbols/config: `svld1_hor_za*` and `svld1_ver_za*`, all marked `__arm_streaming __arm_out("za")`; explicit tile indices like `0`, `1`, `3`, `7`, `15` exercise immediate encoding.
- Dependencies/integration: lowers to `llvm.aarch64.sme.ld1{b,h,w,d,q}.{horiz,vert}.p0`; narrower element sizes require `svbool_t` conversion to `nxv8i1`, `nxv4i1`, etc.
- Risks/study notes: slice arithmetic is part of the API contract; good study points are per-element predicate narrowing and how element width changes both index ranges and intrinsic names.
