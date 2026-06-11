# Research: sources/llvm-project/clang/test/DebugInfo/Generic/bitfield-0-struct.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/bitfield-0-struct.c`
Purpose: regression test for DWARF bitfield member emission around zero-width bitfields on `x86_64` vs `amdgcn`. Important symbols are the struct variants (`First`, `Second`, `Several`, `None_*`) and `FileCheck` prefixes `SEPARATOR/NOSEPARATOR/BOTH`, which encode whether zero-width separators become explicit `DIDerivedType` members. Dependencies/integration: target layout rules, `DIFlagBitField`, offsets, `extraData`, and `aligned(4)` on `None_C`; risk is high brittleness to ABI/layout or frontend debug-info policy changes.
