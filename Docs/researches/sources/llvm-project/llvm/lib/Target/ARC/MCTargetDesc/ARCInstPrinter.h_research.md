# Research: sources/llvm-project/llvm/lib/Target/ARC/MCTargetDesc/ARCInstPrinter.h

Source group: `group-006470-3b2ee163aaee`
Grouped report: `Docs/researches/groups/group-006470-3b2ee163aaee_research.md`

## `sources/llvm-project/llvm/lib/Target/ARC/MCTargetDesc/ARCInstPrinter.h`
Declares the ARC instruction printer interface. Public surface is standard MC printer functionality plus ARC-specific helpers for condition-code and U6 printing.

Integration role:
- Registered by `ARCMCTargetDesc.cpp` for assembly output.
- Generated asm-writer calls into these custom print methods by name.

Study note:
- Overload shim for `printOperand(... Address ...)` exists only to match emitter expectations.
