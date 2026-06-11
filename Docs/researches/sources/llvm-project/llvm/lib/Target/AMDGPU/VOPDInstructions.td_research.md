# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/VOPDInstructions.td

Source group: `group-006469-d58d1360b7e2`
Grouped report: `Docs/researches/groups/group-006469-d58d1360b7e2_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/VOPDInstructions.td`
- Purpose: Defines AMDGPU dual-issue `VOPD` and `VOPD3` encodings plus the generated instruction matrix for valid X/Y instruction pairings on GFX11+.
- Important symbols:
  - `VOPDe`, `VOPD_MADKe`, `VOPD3e`: raw 64/96-bit encodings for dual instructions, MADK duals, and promoted VOPD3 forms.
  - `GFXGenD`: extends `GFXGen` with allowed X/Y pseudo instruction lists and a subtarget predicate.
  - `VOPD_Base`, `VOPD`, `VOPD_MADK`, `VOPD3`: shared instruction classes for ordinary dual issue, literal-bearing MADK duals, and promoted 3-source forms.
  - `VOPDPseudosCommon`, `VOPDYOnlyPseudos*`, `VOPD3X/Y*`: hard-coded legal component sets by generation.
  - `getRenamed`, `getOpcMap`: normalize printed mnemonic names and special-case opcode naming.
- Dependencies and integration:
  - Relies on `VOP_Pseudo`, `VOPProfile`, `VOPD_Component`, `GFXGen`, and pseudo operand/asm fragments defined in `VOPInstructions.td` and the included VOP* subfiles.
  - The `foreach` cartesian-product generation means this file is the main producer of concrete `V_DUAL_*` instruction definitions.
- Configuration/detail notes:
  - `WaveSizePredicate = isWave32` is forced in `VOPD_Base`; visible code only defines VOPD for wave32.
  - `hasSrc2AccX/Y` ties `src2` to `dst` for accumulator-style ops like `v_fmac_f32` and `v_dot2c_*`.
  - MADK pairings switch to 96-bit encodings and special literal operand layouts.
- Risks:
  - The instruction set is assembled through string lists and nested `foreach` loops; valid/invalid pairing bugs would be hard to audit manually.
  - Renaming and opcode-map logic is string-based, not type-based.
  - Combinatorial generation can mask accidental overgeneration or missing exclusions.
