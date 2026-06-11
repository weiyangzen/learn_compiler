# Research: sources/llvm-project/llvm/lib/Target/Hexagon/Disassembler/CMakeLists.txt

Source group: `group-006501-eb7b78b63dea`
Grouped report: `Docs/researches/groups/group-006501-eb7b78b63dea_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/Disassembler/CMakeLists.txt`
- Purpose: build definition for the standalone Hexagon disassembler component.
- Important symbols/configuration: defines `LLVMHexagonDisassembler` from `HexagonDisassembler.cpp`.
- Dependencies: links `HexagonDesc`, `HexagonInfo`, `MC`, `MCDisassembler`, and `Support`.
- Integration role: packages the MC-level decoder as the Hexagon disassembly library and adds it to the overall `Hexagon` component.
- Risks: minimal here; any decode-table or MC dependency changes must stay aligned with the linked Hexagon descriptor/info libraries.
- Study notes: this file is mainly useful for dependency boundaries: the disassembler is MC-layer code, not CodeGen-layer code.
