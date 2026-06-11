# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/EXPInstructions.td

Source group: `group-006447-a3ae4481e301`
Grouped report: `Docs/researches/groups/group-006447-a3ae4481e301_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/EXPInstructions.td`
- Purpose: TableGen definitions for export instructions (`exp` / `export`) across AMDGPU generations, including pseudo ops, real encodings, and SelectionDAG patterns for regular, row-enabled, done, and compressed forms.
- Core structure:
  - `EXPCommon` defines shared operand layout (`tgt`, four sources, `vm`, `compr`, `en`), flags (`EXP=1`, `EXP_CNT=1`, `DisableWQM=1`), and implicit uses (`EXEC`, plus `M0` when `row` is set).
  - `EXP_Pseudo` is the codegen-only semantic form.
  - `EXP_Real_ComprVM` models pre-GFX11 encoding/assembly with `compr` and `vm` modifiers.
  - `EXP_Real_Row` models GFX11+ row-enabled encoding/assembly with `row_en`.
- Important configuration:
  - `HasExportInsts` gates the pseudo definitions.
  - Pre-GFX11: `EXP`/`EXP_DONE` have real forms for SI, VI, GFX10.
  - GFX11+ adds `EXP_ROW` and `EXP_ROW_DONE`.
  - GFX12+/GFX13 also introduce `export` syntax via `VEXPORT_Real`, with `MnemonicAlias<"exp","export">`.
- Dependencies and integration role:
  - Depends on AMDGPU instruction base classes (`InstSI`, `SIMCInstr`, `EXPe_*`) and intrinsic pattern nodes `int_amdgcn_exp`, `int_amdgcn_exp_row`, `int_amdgcn_exp_compr`.
  - Supplies both encoding-family-specific assembly/disassembly metadata and instruction-selection patterns from intrinsics to target instructions.
- Risks and study notes:
  - Semantics shift with generation: GFX11+ moves from `vm/compr` style to row-enabled forms and implicit `M0` use.
  - `done` affects `mayLoad`, which is easy to overlook but matters for scheduling/barrier modeling.
  - Start with `EXPCommon`, then compare `EXP_Real_ComprVM` vs `EXP_Real_Row`; that captures the architectural transition.
