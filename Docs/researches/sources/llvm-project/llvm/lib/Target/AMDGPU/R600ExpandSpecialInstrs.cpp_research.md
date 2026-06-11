# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/R600ExpandSpecialInstrs.cpp

Source group: `group-006453-2bc8ebd31b92`
Grouped report: `Docs/researches/groups/group-006453-2bc8ebd31b92_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/R600ExpandSpecialInstrs.cpp`
- Purpose: post-isel `MachineFunctionPass` that expands R600 pseudo/special ALU ops which must occupy a full 4-slot instruction group, plus some LDS-return and predicate pseudos.
- Key symbols: `R600ExpandSpecialInstrsPass`, `SetFlagInNewMI`, `runOnMachineFunction`, exported pass ID/factory.
- Main transforms:
  - `LDS_*_RET`: inserts a `MOV dst, OQAP`, rewires LDS dest to `OQAP`, copies `pred_sel`.
  - `PRED_X`: materializes a real `PRED_SET*` opcode stored in operand 2, then sets either `update_exec_mask` or `update_pred` depending on `MO_FLAG_PUSH`.
  - `DOT_4`: expands into four slot-specific `DOT4_*` instructions via `buildSlotOfVectorInstruction`, bundles later slots, masks non-destination channels, marks `NOT_LAST` except slot 3.
  - Reduction/vector/cube ops: clones one instruction per channel, remaps src/dst per channel, converts cube pseudos to real opcodes, preserves ALU modifier operands (`clamp`, `literal`, abs/neg flags).
- Dependencies: `R600InstrInfo` for opcode classification/builders/operand lookup/flags, `R600RegisterInfo` for channel/subreg mapping, `finalizeBundles`.
- Integration role: bridges generic/pseudo selection and the packetized R600 clause model; later scheduling/encoding assumes these instructions already fill clauses correctly.
- Risks: pass returns `false` even though it mutates MIR; that is intentional-looking but surprising. Correctness is sensitive to operand naming tables and channel arithmetic. `isReductionOp()` currently returns false in `R600InstrInfo`, so only vector/cube paths are active in this subset.
- Study notes: trace this with `R600InstrInfo::buildSlotOfVectorInstruction`, `addFlag`, and the TableGen definitions for `DOT_4`/`CUBE_*` to understand how pseudo-wide operations become per-slot ALU packets.
