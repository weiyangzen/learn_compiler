# Research: sources/llvm-project/llvm/lib/Target/BPF/BPFAsmPrinter.h

Source group: `group-006493-ba4538748aa0`
Grouped report: `Docs/researches/groups/group-006493-ba4538748aa0_research.md`

## `sources/llvm-project/llvm/lib/Target/BPF/BPFAsmPrinter.h`
Purpose: declares the BPF asm printer.
Important symbols/configuration: overrides init/finalization, operand printers, `emitInstruction`, `emitFunctionBodyEnd`, `emitJumpTableInfo`; stores `BTF*`, `TargetMachine&`, `SawTrapCall`.
Dependencies: `BPFTargetMachine`, `BTFDebug`, `AsmPrinter`.
Integration role: interface for registration and backend emission.
Risks: `TM` is stored as base `TargetMachine&` and cast back via `getBTM()`.
Study notes: header mirrors the printer’s late-emission responsibilities.
