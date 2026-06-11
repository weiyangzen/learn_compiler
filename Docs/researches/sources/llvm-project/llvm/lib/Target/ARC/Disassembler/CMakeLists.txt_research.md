# Research: sources/llvm-project/llvm/lib/Target/ARC/Disassembler/CMakeLists.txt

Source group: `group-006470-3b2ee163aaee`
Grouped report: `Docs/researches/groups/group-006470-3b2ee163aaee_research.md`

## `sources/llvm-project/llvm/lib/Target/ARC/Disassembler/CMakeLists.txt`
Defines the `LLVMARCDisassembler` component library. It builds only `ARCDisassembler.cpp` and links against `ARCInfo`, `CodeGenTypes`, `MCDisassembler`, and `Support`.

Integration role:
- Separates disassembler support from codegen and MC-desc libraries.
- Added to the broader `ARC` component group.
