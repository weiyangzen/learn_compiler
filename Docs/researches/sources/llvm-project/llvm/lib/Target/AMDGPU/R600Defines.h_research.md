# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/R600Defines.h

Source group: `group-006452-d370a8f1b00d`
Grouped report: `Docs/researches/groups/group-006452-d370a8f1b00d_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/R600Defines.h`
- Purpose: central macro/enum header for R600 operand flags, instruction TSFlags, register encoding helpers, operand-name enums, and hardware config-register bitfield macros.
- Important symbols: `MO_FLAG_*`, `GET_FLAG_OPERAND_IDX`, `R600_InstFlag::TIF`, `HAS_NATIVE_OPERANDS`, `HW_REG_MASK`, `HW_CHAN_SHIFT`, `IS_VTX`, `IS_TEX`, `OpName::VecOps`, and config-register macros like `S_NUM_GPRS`, `S_STACK_SIZE`, `S_02880C_KILL_ENABLE`.
- Dependencies: used pervasively by R600 printer/emitter/passes.
- Integration role: shared low-level contract for decoding TSFlags, register encoding layout, and packing shader-config values.
- Risks/study notes: macro-heavy interface means misuse is easy and type safety is low; several later files rely on exact operand index conventions defined here.
