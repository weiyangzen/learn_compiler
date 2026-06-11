# Research: sources/llvm-project/llvm/lib/Target/Hexagon/MCTargetDesc/HexagonBaseInfo.h

Source group: `group-006517-650586a56eff`
Grouped report: `Docs/researches/groups/group-006517-650586a56eff_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/MCTargetDesc/HexagonBaseInfo.h`
Provides cross-layer Hexagon constants and enums: addressing modes, memory access sizes, register type metadata, machine operand target flags, packet/compound groups, parse bits, instruction class bits, and the packed `TSFlags` layout used by instruction descriptors. Its integration role is foundational across backend and MC code, and the main risk is synchronization with TableGen formats (`HexagonInstrFormat*.td`) because many bit positions and masks are hard-coded here.
