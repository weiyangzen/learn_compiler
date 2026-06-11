# Research: sources/llvm-project/llvm/lib/Target/BPF/BPFInstrInfo.h

Source group: `group-006494-f88cd6d60e69`
Grouped report: `Docs/researches/groups/group-006494-f88cd6d60e69_research.md`

## `sources/llvm-project/llvm/lib/Target/BPF/BPFInstrInfo.h`
Declares the target instruction-info hooks BPF customizes. The important surface is small but central: physical copies, pseudo expansion, stack-slot spills/fills, branch analysis/editing, and jump-table index recovery. `BPFInstrInfo` owns a `BPFRegisterInfo` instance and exposes it through `getRegisterInfo()`, making this class the bridge from instruction semantics to register semantics. Use this header to locate late-MI behavior rather than encoding details.
