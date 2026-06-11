# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_while_pn.c

Source group: `group-005161-a656727fd17f`
Grouped report: `Docs/researches/groups/group-005161-a656727fd17f_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_while_pn.c`
- Purpose: Verifies `svwhile*_*` predicate-count intrinsics that return `svcount_t`, covering signed (`ge/gt/le/lt`) and unsigned (`hi/hs/lo/ls`) comparisons plus fixed VL immediates `2` and `4`.
- Important symbols/config: `svcount_t` lowers to `target("aarch64.svcount")`; `SVE_ACLE_FUNC` supports overloaded/non-overloaded APIs; `ATTR` is `__arm_streaming` only under SME.
- Dependencies: `<arm_sve.h>` and AArch64 SVE2.1 or SME2 feature sets. `RUN` lines compile both C and C++ and also do assembly-only acceptance.
- Integration role: Confirms ACLE wrappers select the correct LLVM intrinsics such as `llvm.aarch64.sve.whilege.c8`, `whilehi.c16`, `whilels.c64`, with the lane-size suffix driven by the `c8/c16/c32/c64` spelling and the immediate VL forwarded as an `i32`.
- Risks: Only `int64_t`/`uint64_t` scalar operands are exercised, only VL immediates `2`/`4` are covered, and the file does not test diagnostics for invalid immediates or mismatched feature flags.
- Study notes: Unsigned API spellings are validated indirectly: `svwhilehi_*` is written through `svwhilegt_*_u64`, `svwhilehs_*` through `svwhilege_*_u64`, `svwhilelo_*` through `svwhilelt_*_u64`, and `svwhilels_*` through `svwhilele_*_u64`, with IR proving the unsigned intrinsic mapping.
