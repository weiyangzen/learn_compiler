# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMSystemRegister.td

Source group: `group-006485-bda692487d70`
Grouped report: `Docs/researches/groups/group-006485-bda692487d70_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMSystemRegister.td`
- Defines searchable TableGen metadata for ARM M-class system registers and banked registers, not code-generation scheduling: `MClassSysReg` computes multiple encodings plus feature requirements, and `BankedReg` maps architectural banked names to encodings.
- Important configuration objects are `MClassSysRegsList` with lookup indexes by name and encoding variants, PAC/TrustZone/V7/V8M/DSP feature-gated register definitions, and `BankedRegsList` with a primary-key lookup by encoding.
- Its integration role is assembler/disassembler/parser support via generated searchable tables; risks are manual encoding accuracy and alias management, because any wrong record directly affects register-name parsing/printing and feature validation.
