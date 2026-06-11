# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/VIInstrFormats.td

Source group: `group-006466-931be8774998`
Grouped report: `Docs/researches/groups/group-006466-931be8774998_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/VIInstrFormats.td`
- Purpose: adds VI-specific instruction encoding format subclasses.
- Important symbols: `EXPe_vi` sets `Inst{31-26} = 0x31`; `VINTRPe_vi<op>` sets `Inst{31-26} = 0x35`.
- Integration role: these classes are reusable encoding templates for later VI real-instruction definitions elsewhere in the AMDGPU TableGen files.
- Dependencies: inherited base classes `EXPe_ComprVM` and `VINTRPe<op>`.
- Risks/study notes: this file is minimal but ABI-relevant, since the fixed opcode bit slices define the binary encoding family for any instruction that reuses these classes.
