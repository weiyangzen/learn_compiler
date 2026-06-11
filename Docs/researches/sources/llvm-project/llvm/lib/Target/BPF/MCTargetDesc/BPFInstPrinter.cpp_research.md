# Research: sources/llvm-project/llvm/lib/Target/BPF/MCTargetDesc/BPFInstPrinter.cpp

Source group: `group-006495-89171e2e578e`
Grouped report: `Docs/researches/groups/group-006495-89171e2e578e_research.md`

## `sources/llvm-project/llvm/lib/Target/BPF/MCTargetDesc/BPFInstPrinter.cpp`
Purpose: prints BPF `MCInst` objects as assembly. Important symbols: `printOperand`, `printMemOperand`, `printImm64Operand`, and `printBrTargetOperand`, plus generated writer code from `BPFGenAsmWriter.inc`. Integration role: formats registers, signed immediates, memory syntax, and branch displacements for assembler/disassembler output. Risk/study: branch printing deliberately narrows some immediates to 16/32 bits based on opcode.
