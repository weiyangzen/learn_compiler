# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_rsra.c

Source group: `group-005154-4c4d98dffb90`
Grouped report: `Docs/researches/groups/group-005154-4c4d98dffb90_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_rsra.c`
- Purpose: Tests non-predicated rounding shift-right-accumulate intrinsics `svrsra` for signed and unsigned vectors with immediate counts.
- Important symbols/config: same full-name/overloaded ACLE macro; each width checks immediates `1` and the full lane width (`8/16/32/64`).
- Lowering details: signed variants use `llvm.aarch64.sve.srsra.*`, unsigned variants use `llvm.aarch64.sve.ursra.*`; source shape is accumulator `op1`, shifted addend `op2`, and constant immediate.
- Dependencies/integration role: verifies that Clang emits direct immediate arithmetic intrinsics without predication scaffolding and preserves width-specific IR signatures.
- Risks/study notes: no masked variants are present, so this file is purely about immediate encoding and signedness selection; it does not exercise frontend rejection of out-of-range shift amounts.
