# Research: sources/llvm-project/llvm/lib/Target/BPF/BPFCallingConv.td

Source group: `group-006493-ba4538748aa0`
Grouped report: `Docs/researches/groups/group-006493-ba4538748aa0_research.md`

## `sources/llvm-project/llvm/lib/Target/BPF/BPFCallingConv.td`
Purpose: defines BPF calling conventions and callee-saved register sets in TableGen.
Important symbols/configuration: `RetCC_BPF64`, `CC_BPF64`, `RetCC_BPF32`, `CC_BPF32`, `CSR`, `CSR_PreserveAll`; 32-bit ALU mode uses shadow register assignments between `W*` and `R*`.
Dependencies: register definitions from included TD files.
Integration role: feeds generated calling-convention lowering for instruction selection and ABI handling.
Risks: BPF stack argument support is declared but effectively unsupported beyond `CCAssignToStack<8,8>` comments; ALU32 shadow-register behavior is ABI-sensitive.
Study notes: this is the ABI summary for arguments/returns/saved regs.
