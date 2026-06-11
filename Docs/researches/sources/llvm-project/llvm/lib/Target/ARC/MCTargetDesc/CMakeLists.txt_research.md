# Research: sources/llvm-project/llvm/lib/Target/ARC/MCTargetDesc/CMakeLists.txt

Source group: `group-006470-3b2ee163aaee`
Grouped report: `Docs/researches/groups/group-006470-3b2ee163aaee_research.md`

## `sources/llvm-project/llvm/lib/Target/ARC/MCTargetDesc/CMakeLists.txt`
Build file for `LLVMARCDesc`. It compiles the MC descriptor, asm info, and instruction printer, linking against `MC`, `Support`, and `ARCInfo`.

Integration role:
- Forms the MC-description library consumed by both codegen and disassembler pieces.
