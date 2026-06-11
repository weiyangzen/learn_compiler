# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/SIDefines.h

Source group: `group-006454-a85864afe46f`
Grouped report: `Docs/researches/groups/group-006454-a85864afe46f_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIDefines.h`
Purpose: large ABI/binary-tooling constants header for SI/GCN encodings, instruction flags, operand classes, register flags, cache policy bits, sendmsg/hwreg encodings, swizzle/DPP enums, export targets, and many register-field macros. Important symbols: `SIRCFlags`, `SIInstrFlags`, `AMDGPU::OperandType`, `SISrcMods`, `SIEncodingFamily`, `AMDGPU::EncValues/HWEncoding/CPol`, `SendMsg`, `Hwreg`, `MTBUFFormat`, `Swizzle`, `DPP`, `Exp`, plus numerous register programming macros like `R_00B848_COMPUTE_PGM_RSRC1`. Integration/risk: this is shared low-level encoding truth; comments repeatedly warn it must stay synchronized with TableGen field layouts, so drift here directly breaks assembler/disassembler/codegen agreement.
