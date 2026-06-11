# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_sublb.c

Source group: `group-005155-4f7ab8872fa1`
Grouped report: `Docs/researches/groups/group-005155-4f7ab8872fa1_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_sublb.c`
- Purpose: Tests signed and unsigned subtract-long-bottom intrinsics `svsublb*`, plus scalar RHS variants.
- Important symbols/config: Signed forms lower to `ssublb`, unsigned to `usublb`; scalar RHS paths use splat materialization before the call.
- Dependencies: `arm_sve.h`, `+sve2`, LLVM `ssublb`/`usublb` intrinsics, `FileCheck`.
- Integration role: Verifies Clang widens lane types and selects signedness-specific subtract-long intrinsics for lower-half operations.
- Risks: Only bottom-half forms are shown; top-half `sublt`-style counterparts would need separate coverage.
- Study notes: This file is a clean example of when signedness changes the intrinsic family name, unlike `subhnb` where signed/unsigned share the same IR opcode family.
