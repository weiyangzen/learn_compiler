# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUMIRFormatter.cpp

Source group: `group-006438-ba897a616267`
Grouped report: `Docs/researches/groups/group-006438-ba897a616267_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUMIRFormatter.cpp`
- Purpose: AMDGPU-specific MIR formatter/parser for immediate mnemonics (`s_waitcnt`, `s_waitcnt_depctr`, `s_delay_alu`) and custom pseudo source values.
- Key symbols/deps/integration: `printImm`, `parseImmMnemonic`, `printSWaitcntImm`, `printSWaitAluImm`, `printSDelayAluImm`, and matching parse helpers; depends on `AMDGPUBaseInfo` bitfield encode/decode helpers, ISA-version-specific masks, and `SIMachineFunctionInfo` for `GWSResource`.
- Risks/study notes: parsing allows legacy raw integers for compatibility, some bounds are strict (`Num >= Max` rejected), and the string grammar is target-specific enough that MIR tests are the main stability surface.
