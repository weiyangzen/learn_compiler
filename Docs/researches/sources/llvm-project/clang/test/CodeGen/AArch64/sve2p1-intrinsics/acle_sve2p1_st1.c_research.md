# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_st1.c

Source group: `group-005159-ad1d4447f4a7`
Grouped report: `Docs/researches/groups/group-005159-ad1d4447f4a7_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_st1.c`
- Purpose: large coverage matrix for predicated `svst1` and `svst1_vnum` multi-vector stores (`x2`, `x4`) across integer, floating, and `mfloat8` element types.
- Important symbols/config: `SVE_ACLE_FUNC` supports overloaded forms; `ATTR` becomes `__arm_streaming` under SME; both direct and `vnum` offset forms are tested. `svcount_t` is the predicate/count input for all stores.
- Dependencies: `arm_sve.h`; store intrinsics `llvm.aarch64.sve.st1.pn.x{2,4}.*`; `llvm.vscale.i64()` plus pointer arithmetic for `vnum` cases.
- Integration role: verifies ACLE tuple store builtins lower to width- and arity-specific PN-store intrinsics, and that `vnum` addressing is scaled by vector-length bytes, not element count.
- Risks: this is broad but shallow; no load/store alias behavior or runtime correctness, only codegen shape. Floating `vnum` parameters are converted with `fptosi`, which is intentional here but easy to overlook.
- Study notes: the `vnum` tests are especially ABI/tooling relevant because they expose how scalable vector offsets become byte GEPs. `mfloat8` reuses `i8`-typed storage intrinsics in IR.
