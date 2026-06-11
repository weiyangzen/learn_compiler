# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUMIRFormatter.h

Source group: `group-006438-ba897a616267`
Grouped report: `Docs/researches/groups/group-006438-ba897a616267_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUMIRFormatter.h`
- Purpose: declares the AMDGPU MIR formatter override points.
- Key symbols/deps/integration: overrides for `printImm`, `parseImmMnemonic`, and `parseCustomPseudoSourceValue`, plus private helpers for waitcnt/wait_alu/delay_alu formatting; depends on `MIRFormatter` and `AMDGPUBaseInfo`.
- Risks/study notes: thin interface layer; any format drift between printer and parser will show up as MIR round-trip breakage rather than compile-time issues.
