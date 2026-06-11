# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_ldr_str_zt.c

Source group: `group-005116-d910f0223366`
Grouped report: `Docs/researches/groups/group-005116-d910f0223366_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_ldr_str_zt.c`
Purpose: tiny test for tile register transfer intrinsics `svldr_zt` and `svstr_zt`, ensuring they lower to `llvm.aarch64.sme.ldr.zt.p0` and `str.zt.p0`. Important configuration is `__arm_streaming_compatible` plus `__arm_out("zt0")`/`__arm_in("zt0")`, showing the ABI state annotation for ZT0; risk is narrow coverage because only slot `0` and plain pointer operands are exercised.
