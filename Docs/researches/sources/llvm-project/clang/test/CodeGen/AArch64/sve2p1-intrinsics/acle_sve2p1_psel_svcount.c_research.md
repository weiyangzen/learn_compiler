# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_psel_svcount.c

Source group: `group-005159-ad1d4447f4a7`
Grouped report: `Docs/researches/groups/group-005159-ad1d4447f4a7_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_psel_svcount.c`
- Purpose: same `psel` family as above, but for `svcount_t` predicates, validating conversions through the target-specific count type.
- Important symbols/config: `ATTR` is `__arm_streaming` only under SME; duplicate RUN lines exercise SVE2.1 and SME2 C/C++ builds.
- Dependencies: `arm_sve.h`; `llvm.aarch64.sve.convert.to.svbool.taarch64.svcountt`; `...convert.from.svbool.taarch64.svcountt`; width-specific `psel` intrinsics.
- Integration role: checks ABI-relevant lowering of `svcount_t` values into predicate IR, selection, then conversion back to `svcount_t`.
- Risks: repeated RUN lines look redundant; only one direction and a small set of widths are validated.
- Study notes: this file is the clearest example that `svcount_t` is not a plain vector type in IR and must round-trip through dedicated conversion intrinsics.
