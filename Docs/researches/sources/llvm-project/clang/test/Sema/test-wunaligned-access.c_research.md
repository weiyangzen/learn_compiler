# Research: sources/llvm-project/clang/test/Sema/test-wunaligned-access.c

Source group: `group-006057-871369dad0fa`
Grouped report: `Docs/researches/groups/group-006057-871369dad0fa_research.md`

## `sources/llvm-project/clang/test/Sema/test-wunaligned-access.c`
- Purpose: exhaustive warning matrix for `-Wunaligned-access` in C when packed or pragmatically packed outer records contain less-aligned inner records.
- Important symbols/configuration: many `T*`, `U*`, `A*` structs across six sets; uses `__attribute__((packed))`, `aligned`, and `#pragma pack(push, N)` combinations.
- Dependencies/integration: ARMv7 target with `-emit-llvm` to force layout; warning depends on target alignment rules and actual record layout.
- Risks/study notes: ABI/layout sensitive and intentionally exhaustive; use it to study exactly when Clang blames the outer field vs the nested record type.
