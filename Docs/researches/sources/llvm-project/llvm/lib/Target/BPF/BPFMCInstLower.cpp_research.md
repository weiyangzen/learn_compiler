# Research: sources/llvm-project/llvm/lib/Target/BPF/BPFMCInstLower.cpp

Source group: `group-006494-f88cd6d60e69`
Grouped report: `Docs/researches/groups/group-006494-f88cd6d60e69_research.md`

## `sources/llvm-project/llvm/lib/Target/BPF/BPFMCInstLower.cpp`
Lowers `MachineInstr` to `MCInst` for asm/object emission. `Lower` maps machine operand kinds to `MCOperand`, skipping implicit registers and register masks, and delegates symbol creation through `GetGlobalAddressSymbol`, `GetExternalSymbolSymbol`, and `LowerSymbolOperand`. The code assumes only jump-table indices may carry offsets; other symbol offsets trigger `llvm_unreachable`. This is the final MI-to-MC bridge, so mistakes here affect assembly printing/object generation rather than instruction selection.
