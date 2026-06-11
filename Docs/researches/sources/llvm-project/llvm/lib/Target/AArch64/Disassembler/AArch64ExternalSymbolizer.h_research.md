# Research: sources/llvm-project/llvm/lib/Target/AArch64/Disassembler/AArch64ExternalSymbolizer.h

Source group: `group-006423-c59d32b13067`
Grouped report: `Docs/researches/groups/group-006423-c59d32b13067_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/Disassembler/AArch64ExternalSymbolizer.h`
- Declares `AArch64ExternalSymbolizer` as an `MCExternalSymbolizer` specialization for AArch64 disassembly.
- Constructor just forwards context, relocation info, and callback hooks to the base class.
- The only target-specific override is `tryAddingSymbolicOperand(...)`, which is where Mach-O/AArch64-specific symbolic formatting lives.
- Study note: the interface shows symbolization is deliberately separated from bit decoding; this helps keep object-format policy out of `AArch64Disassembler` itself.
