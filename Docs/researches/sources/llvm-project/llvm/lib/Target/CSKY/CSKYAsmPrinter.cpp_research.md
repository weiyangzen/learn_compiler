# Research: sources/llvm-project/llvm/lib/Target/CSKY/CSKYAsmPrinter.cpp

Source group: `group-006495-89171e2e578e`
Grouped report: `Docs/researches/groups/group-006495-89171e2e578e_research.md`

## `sources/llvm-project/llvm/lib/Target/CSKY/CSKYAsmPrinter.cpp`
Purpose: CSKY machine-to-assembly printer with custom constant-pool/TLS lowering, attribute emission, pseudo expansion, and compressed-instruction output. Key symbols: `EmitToStreamer`, `expandTLSLA`, `emitCustomConstantPool`, `emitMachineConstantPoolValue`, `emitInstruction`, and `emitAttributes`; it depends on `CSKYMCInstLower`, `CSKYTargetStreamer`, and generated compression/pseudo-lowering code. Integration role: backend endpoint from `MachineInstr` to textual/object emission, including custom constant-pool serialization and ELF attribute sections. Risks/study: constant-pool state is tracked manually, some operand printing assumes simple forms, and TLS/PC-relative constant-pool expressions are easy to misread.
