# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_mopa_nonwide.c

Source group: `group-005118-f8a01338b748`
Grouped report: `Docs/researches/groups/group-005118-f8a01338b748_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_mopa_nonwide.c`
- Purpose: checks SME2.1 non-wide `mopa`/`mops` lowering for `bf16` and `f16` ZA16 operations.
- Important symbols/config: uses `SME_ACLE_FUNC` with 3 fragments, `SME_OVERLOADED_FORMS`, `-fclang-abi-compat=latest`, `-O2`, and target features `+sme +sme2p1 +sme-b16b16 +sme-f16f16`. It also checks direct assembly acceptance for C++ overloaded forms.
- Dependencies: `<arm_sme.h>`, predicate conversion intrinsics from `svbool_t`, and non-wide LLVM intrinsics `llvm.aarch64.sme.mopa` / `mops` over `nxv8bf16` and `nxv8f16`.
- Integration role: validates a newer non-wide instruction family where destination ZA precision matches the source precision (`za16`), rather than using a widening `.wide` form. O2-generated IR is checked directly, not after extra `opt` passes.
- Risks: these tests are ABI- and optimization-sensitive because of `-fclang-abi-compat=latest` and `-O2`; small frontend ABI changes could alter signatures or attributes. Coverage is intentionally narrow to f16/bf16 and immediate selector `0`.
- Study notes: the main distinction from `acle_sme2_mop.c` is architectural generation and precision: `sme2p1` plus non-wide `mopa/mops` instead of `smopa/umopa/...` widening outer products.
