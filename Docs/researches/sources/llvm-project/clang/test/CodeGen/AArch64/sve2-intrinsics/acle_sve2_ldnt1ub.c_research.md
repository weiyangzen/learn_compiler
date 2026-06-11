# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_ldnt1ub.c

Source group: `group-005149-86bfb01b6662`
Grouped report: `Docs/researches/groups/group-005149-86bfb01b6662_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_ldnt1ub.c`
- Purpose: unsigned-byte counterpart to `ldnt1sb`, testing `svldnt1ub_*` gather loads.
- Important symbols/config: same ACLE naming macro, same C/C++ and overloaded-form coverage, same `aarch64-registered-target` gate.
- Dependencies and lowering: identical addressing families to `ldnt1sb`, but IR widens via `zext` instead of `sext`; `u32offset` again uses `...gather.uxtw...`.
- Integration role: ensures Clang distinguishes unsigned byte loads from signed byte loads at the IR extension step while keeping the same gather addressing selection.
- Risks/study notes: useful contrast file for `ldnt1sb`; the main semantic pivot is `zext` vs `sext`, not different gather intrinsics.
