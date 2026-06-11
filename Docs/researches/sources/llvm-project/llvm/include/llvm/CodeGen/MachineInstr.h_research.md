# Research: sources/llvm-project/llvm/include/llvm/CodeGen/MachineInstr.h

Source group: `group-006175-d344c939420e`
Grouped report: `Docs/researches/groups/group-006175-d344c939420e_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachineInstr.h`
- Purpose: declares the core MIR instruction class, including operand storage, flags, metadata/memory operands, bundle semantics, debug-info handling, register queries, mutation helpers, and printing.
- Important symbols: `MachineInstr` fields for `MCInstrDesc`, parent block, recycled operand array, `Flags`, `AsmPrinterFlags`, cached `Opcode`, `DebugInstrNum`, and compact `Info` storage for MMOs/symbols/metadata; large enums `CommentFlag`, `MIFlag`, `QueryType`, `MICheckType`; nested `ExtraInfo` trailing-object container; extensive APIs for property queries (`isCall`, `mayLoad`, `isDebugValueLike`, etc.), register-use/def discovery, bundling/unbundling, memref/symbol/metadata management, debug-numbering/substitution support, and destructive edits.
- Dependencies/integration: depends on `MachineOperand`, `MachineMemOperand`, `MCInstrDesc`, debug info, inline asm, target opcode metadata, allocators/recyclers, and `MachineFunction` ownership. This is the main unit manipulated by almost every backend pass.
- Risks: many invariants are manual and performance-sensitive: operand ordering is fixed, bundling flags are partially auto-maintained, extra info has multiple inline/out-of-line representations, and numerous APIs assume parent/function context exists. Debug instructions and debug operand conventions are specialized and easy to misuse. Register queries differ subtly for physical vs virtual registers and for partial defs.
- Study notes: this header is dense because `MachineInstr` is both data model and utility surface. Learn the major axes separately: storage/layout, bundle semantics, debug instruction forms, register analysis helpers, memory-effect queries, and mutation APIs.
