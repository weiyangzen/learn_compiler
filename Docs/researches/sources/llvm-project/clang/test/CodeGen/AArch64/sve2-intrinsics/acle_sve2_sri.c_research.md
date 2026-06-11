# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_sri.c

Source group: `group-005155-4f7ab8872fa1`
Grouped report: `Docs/researches/groups/group-005155-4f7ab8872fa1_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_sri.c`
- Purpose: Covers `svsri*_n_*`, shift-right-insert intrinsics for all integer widths and signed/unsigned aliases.
- Important symbols/config: Same ABI and macro pattern as `sli.c`; both signed and unsigned forms lower to the same `llvm.aarch64.sve.sri.*` family.
- Dependencies: `arm_sve.h`, `+sve2`, LLVM `sri` intrinsics, `FileCheck`.
- Integration role: Completes the left/right insert pair with `sli.c`, ensuring ACLE frontend names map correctly for right-shift insertion.
- Risks: Structural only; since signed and unsigned paths share IR names, type-only mistakes outside emitted IR could escape.
- Study notes: Immediate coverage again hits the full-lane-width values, showing the test suite likes explicit range endpoints.
