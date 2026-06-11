# Research: sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchAsmPrinter.h

Source group: `group-006520-d6115f0e5cf1`
Grouped report: `Docs/researches/groups/group-006520-d6115f0e5cf1_research.md`

## `sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchAsmPrinter.h`
Class declaration for `LoongArchAsmPrinter`, the target-specific `AsmPrinter` subclass. It exposes the instruction emission path, inline-asm formatting hooks, statepoint/patchable lowering helpers, XRay sled emission, generated pseudo expansion entrypoint, and the `lowerOperand` wrapper needed by TableGen-generated code. This file’s main value for study is structural: it shows which behaviors are custom rather than inherited from generic LLVM assembly printing.
