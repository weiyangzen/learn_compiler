# Research: sources/llvm-project/llvm/lib/Target/LoongArch/Disassembler/CMakeLists.txt

Source group: `group-006520-d6115f0e5cf1`
Grouped report: `Docs/researches/groups/group-006520-d6115f0e5cf1_research.md`

## `sources/llvm-project/llvm/lib/Target/LoongArch/Disassembler/CMakeLists.txt`
Build rule for the disassembler-side component library `LLVMLoongArchDisassembler`. It consists only of `LoongArchDisassembler.cpp`, links against `LoongArchDesc`, `LoongArchInfo`, `MC`, `MCDisassembler`, and `Support`, and is attached to the umbrella `LoongArch` component. Integration role is narrow but important: it is the MC disassembly half paired with the assembler/parser stack.
