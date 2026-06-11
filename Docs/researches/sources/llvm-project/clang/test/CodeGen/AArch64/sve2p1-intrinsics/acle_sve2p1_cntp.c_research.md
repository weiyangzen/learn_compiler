# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_cntp.c

Source group: `group-005157-7c71fadce08c`
Grouped report: `Docs/researches/groups/group-005157-7c71fadce08c_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_cntp.c`
Purpose: checks `svcntp_c8/c16/c32/c64` count-predicate intrinsics on `svcount_t` for vector-length multipliers `2` and `4`. Important symbol is `ATTR`, switching to `__arm_streaming` for SME, and the IR target type `target("aarch64.svcount")` used by `llvm.aarch64.sve.cntp.*`. Dependencies are `arm_sve.h`, SVE2.1 or SME2 feature sets, and `-O1` emission; integration role is verifying that the new `svcount_t` ACLE surface maps to the dedicated opaque count type in LLVM IR. Risks are ABI/type-lowering drift for `svcount_t` and wrong immediate forwarding. Study note: this file is one of the clearer examples of newer SVE tuple/count abstractions lowering to non-vector target types.
