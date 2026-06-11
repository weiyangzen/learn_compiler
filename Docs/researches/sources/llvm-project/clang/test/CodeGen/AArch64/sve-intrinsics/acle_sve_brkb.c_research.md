# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_brkb.c

Source group: `group-005124-dd109676dcb9`
Grouped report: `Docs/researches/groups/group-005124-dd109676dcb9_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_brkb.c`
- Purpose: companion regression for `svbrkb`, the break-before predicate intrinsic.
- Important symbols/config: identical test scaffolding to `brka`, but targets `svbrkb_b_z` and `svbrkb_b_m`.
- Dependencies: `<arm_sve.h>`, `llvm.aarch64.sve.brkb.z.nxv16i1`, `llvm.aarch64.sve.brkb.nxv16i1`.
- Integration role: ensures Clang selects the correct `brkb` intrinsic family and preserves the inactive predicate operand in `_m` form.
- Risks: easy copy/paste maintenance hazard with `brka`; value here is mostly opcode selection, not complex lowering behavior.
- Study notes: compare with `brka.c` to isolate the opcode-level difference without extra noise.
