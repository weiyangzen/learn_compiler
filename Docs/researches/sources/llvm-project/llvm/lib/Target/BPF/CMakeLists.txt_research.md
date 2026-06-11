# Research: sources/llvm-project/llvm/lib/Target/BPF/CMakeLists.txt

Source group: `group-006495-89171e2e578e`
Grouped report: `Docs/researches/groups/group-006495-89171e2e578e_research.md`

## `sources/llvm-project/llvm/lib/Target/BPF/CMakeLists.txt`
Purpose: builds the BPF target codegen component and its generated tables. Important configuration: extensive `tablegen(...)` for asm/disasm/isel/register/global-isel outputs, `add_llvm_target(BPFCodeGen ...)`, and link dependencies on `AsmPrinter`, `MC`, `SelectionDAG`, `GlobalISel`, `BPFDesc`, and `BPFInfo`. Integration role: wires `BTFDebug.cpp` and all BPF backend pieces into LLVM’s `BPF` component, then adds `AsmParser`, `Disassembler`, `MCTargetDesc`, and `TargetInfo` subdirs. Study note: this file is the map of which BPF sources are in the codegen library versus MC/Info libraries.
