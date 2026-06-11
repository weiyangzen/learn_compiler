# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonDepInstrIntrinsics.inc

Source group: `group-006505-39020c8172fc`
Grouped report: `Docs/researches/groups/group-006505-39020c8172fc_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonDepInstrIntrinsics.inc`

Purpose: auto-generated include fragment that maps Hexagon backend instruction opcodes to LLVM Hexagon intrinsic IDs. The opening comment says it was created from `include/llvm/IR/IntrinsicsHexagon.h`, so this is generated data rather than hand-written lowering logic.

Important symbols/configuration:
- `#ifdef GET_SCALAR_INTRINSICS` gates a large table of scalar/predicate/load-store/DSP-style mappings written as `{Hexagon::Opcode, Intrinsic::hexagon_name}` pairs.
- `#ifdef GET_HVX_INTRINSICS` gates HVX vector mappings written as `{Hexagon::Opcode, Intrinsic::hexagon_name, Intrinsic::hexagon_name_128B}` triples, which encode both standard and 128-byte HVX intrinsic variants.
- The symbol pattern is systematic: `Hexagon::...` is the target opcode enum entry, and `Intrinsic::hexagon_...` is the corresponding LLVM IR intrinsic enum.

Dependencies:
- Depends on Hexagon opcode enum definitions being available under `Hexagon::`.
- Depends on LLVM intrinsic enum definitions under `Intrinsic::`, specifically Hexagon-target intrinsics.
- Depends on inclusion context providing a matching table element type for 2-field scalar entries and 3-field HVX entries.

Integration role:
- Serves as backend table data for code that needs a direct opcode-to-intrinsic correspondence.
- Separates scalar and HVX coverage with preprocessor switches so the same generated file can populate different tables or compilation units.
- HVX entries explicitly preserve vector-width-specific ABI/codegen distinctions by carrying both default and `_128B` intrinsic IDs.

Risks:
- Because it is generated, manual edits are likely to be overwritten and should not be treated as authoritative fixes.
- Any generator drift between `Hexagon::` opcode names and `Intrinsic::hexagon_*` names would silently corrupt backend mappings.
- HVX width handling is easy to misuse: scalar entries have 2 fields, HVX entries 3, and `_128B` variants must stay aligned with the base intrinsic.
- There is no validation logic here; correctness relies entirely on upstream enum stability and generator accuracy.

Study notes:
- Read this as a catalog, not an algorithm.
- The naming groups reveal backend coverage areas: `A*` arithmetic, `C*` compare/control, `F*` floating-point, `L*` loads, `M*` multiply/DSP, `S*` shifts/shuffles/stores, `Y*` cache/DMA, `V6_*` HVX vector ops.
- For research on a specific intrinsic or opcode family, this file is useful as the quickest cross-reference between machine instruction naming and LLVM intrinsic naming.
