# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_sub.c

Source group: `group-005119-10c5050d2673`
Grouped report: `Docs/researches/groups/group-005119-10c5050d2673_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_sub.c`
Purpose: validates SME2 subtraction forms that write into or accumulate within ZA.

Important symbols/config:
- `RUN` lines require `+sme +sme2 +sme-i16i64 +sme-f64f64` and `-fclang-abi-compat=latest`.
- Uses `__arm_streaming __arm_inout("za")`, reflecting destructive ZA updates.
- `SVE_ACLE_FUNC` drives overloaded and non-overloaded spelling.
- Three visible groups:
  - `svsub_write_single...`: tuple minus single vector, writing ZA.
  - `svsub_write_multi...`: tuple minus tuple, writing ZA.
  - `svsub_za{32,64}...`: accumulate/subtract directly into ZA from tuples.
- IR checks target `@llvm.aarch64.sme.sub.write{.single}.za...` and `@llvm.aarch64.sme.sub.za{32,64}...`.

Dependencies/integration role:
- Connects ACLE ZA-write intrinsics to LLVM’s side-effecting ZA intrinsics and validates tuple arity/type routing.
- Uses both integer and floating forms where feature flags permit.

Risks/study notes:
- Since functions return `void`, correctness is entirely in side-effect intrinsic selection and argument packing.
- The extra feature flags are part of the contract; missing them would change test validity more than function bodies.
