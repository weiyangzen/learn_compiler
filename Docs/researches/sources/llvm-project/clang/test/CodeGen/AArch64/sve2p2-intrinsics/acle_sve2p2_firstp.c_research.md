# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2p2-intrinsics/acle_sve2p2_firstp.c

Source group: `group-005161-a656727fd17f`
Grouped report: `Docs/researches/groups/group-005161-a656727fd17f_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2p2-intrinsics/acle_sve2p2_firstp.c`
- Purpose: Tests scalar-returning predicate query intrinsics `svfirstp_b8/b16/b32/b64`.
- Important symbols/config: No overloaded-form macro is needed; SME builds use `"arm_sme.h"` plus `STREAMING __arm_streaming`, otherwise `"arm_sve.h"`.
- Dependencies: SVE2.2/SME2.2 feature-gated runs with `opt`, plus C++ mangling checks. Narrower predicate sizes use `llvm.aarch64.sve.convert.from.svbool.*`.
- Integration role: Verifies Clang lowers each API spelling to `llvm.aarch64.sve.firstp.*` with the predicate width matching the element-size suffix.
- Risks: Only predicate-to-scalar lowering is checked. The file does not validate the meaning of the returned `int64_t`, just that the call is emitted.
- Study notes: `b8` uses the raw `svbool_t` shape directly; `b16/b32/b64` prove that boolean-width specialization is encoded through conversion intrinsics rather than different source-level parameter types.
