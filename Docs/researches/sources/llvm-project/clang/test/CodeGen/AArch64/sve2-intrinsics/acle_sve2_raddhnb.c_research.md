# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_raddhnb.c

Source group: `group-005153-a7704f76fd21`
Grouped report: `Docs/researches/groups/group-005153-a7704f76fd21_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_raddhnb.c`
- Purpose: tests rounded add-and-narrow-bottom builtins `svraddhnb*`, with vector-vector and vector-scalar (`_n_`) forms for signed and unsigned types.
- Important symbols/config: standard overloaded/non-overloaded ACLE macro; `RUN:` lines enable `+sve +sve2`; no predicate operands because these are unpredicated operations.
- Dependencies and lowering: checks direct lowering to `llvm.aarch64.sve.raddhnb.*`; scalar forms materialize lane splats via `insertelement`/`shufflevector`.
- Integration role: verifies frontend coverage of mixed-width arithmetic narrowing operations, not just saturating/subtractive ones.
- Risks: because signed and unsigned lower to the same intrinsic family here, type-driven correctness depends on Clang’s type system more than on distinct intrinsic names.
- Study notes: “hnb” indicates high-half style arithmetic followed by narrowing into the bottom result lanes; `_n_` cases show the standard scalar-to-vector expansion pattern reused across the test suite.
