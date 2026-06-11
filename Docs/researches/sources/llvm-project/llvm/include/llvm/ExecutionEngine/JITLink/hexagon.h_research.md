# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITLink/hexagon.h

Source group: `group-006190-9d537c023d3c`
Grouped report: `Docs/researches/groups/group-006190-9d537c023d3c_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITLink/hexagon.h`
- Purpose: shared Hexagon relocation definitions and inline fixup logic. Important symbols are `EdgeKind_hexagon`, bit-spreading helper `applyMask`, mask lookup helpers (`findMaskR6/R8/R11/R16`), and `applyFixup`.
- Dependencies / integration: patches instruction encodings using relocation-specific masks and supports duplex-instruction special cases. Risks and study notes: several relocations depend on runtime instruction-shape recognition; unsupported instruction forms produce `JITLinkError` rather than silent fallback.
