# Research: sources/llvm-project/llvm/lib/Target/AArch64/Disassembler/CMakeLists.txt

Source group: `group-006423-c59d32b13067`
Grouped report: `Docs/researches/groups/group-006423-c59d32b13067_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/Disassembler/CMakeLists.txt`
- Builds `LLVMAArch64Disassembler` from `AArch64Disassembler.cpp` and `AArch64ExternalSymbolizer.cpp`, and adds it to the `AArch64` component.
- Uses the same parent include directories pattern as the asm parser so generated target headers are visible.
- Link dependencies are target metadata/utilities plus MC disassembly infrastructure: `AArch64Desc`, `AArch64Info`, `AArch64Utils`, `MC`, `MCDisassembler`, `Support`.
- `add_dependencies(... AArch64CommonTableGen)` makes the library wait for shared generated AArch64 tables; without that, the included generated decoder/instr-info files would be missing.
