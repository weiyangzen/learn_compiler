# Research: sources/llvm-project/llvm/lib/CodeGen/GlobalISel/LegacyLegalizerInfo.cpp

Source group: `group-006280-3e3c43247911`
Grouped report: `Docs/researches/groups/group-006280-3e3c43247911_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/GlobalISel/LegacyLegalizerInfo.cpp`
- Purpose: legacy legality-table engine that maps `(opcode, type index, LLT)` to a `LegacyLegalizeAction` plus a target type.
- Important symbols/config:
  - `operator<<` formats `LegacyLegalizeAction`.
  - Constructor seeds default scalar actions/strategies for common generic ops (`G_ANYEXT`, `G_TRUNC`, `G_INTRINSIC*`, `G_ADD`, `G_LOAD`, `G_STORE`, `G_BRCOND`, etc.).
  - `computeTables` expands sparse per-op/type specifications into scalar/pointer/vector lookup tables.
- Dependencies/integration:
  - Bridges old-style legalizer policy into the modern `LegalityQuery`/`LLT` world.
  - Uses strategy callbacks such as `widenToLargerTypesAndNarrowToLargest`, `unsupportedForDifferentSizes`, `moreToWiderTypesAndLessToWidest`.
- Behavior highlights:
  - Separates scalar, pointer-by-address-space, and vector-by-element-size actions.
  - Vector legalization is two-stage: legalize element size first, then lane count.
  - `findAction` interprets transition markers like `NarrowScalar`/`WidenScalar`/`MoreElements` by searching for the next concrete legal anchor.
- Risks:
  - Commented as inefficient and not ideal for odd LLTs; repeated searches are linear-ish.
  - The action-vector encoding is subtle; invalid partial specs or unsupported gaps can misroute legalization.
  - Pointer handling assumes bitwidth cannot be meaningfully changed.
- Study notes:
  - Read `computeTables`, then `findAction`, then `findScalarLegalAction`/`findVectorLegalAction`.
  - This file explains how sparse legal specs become executable decision tables.
