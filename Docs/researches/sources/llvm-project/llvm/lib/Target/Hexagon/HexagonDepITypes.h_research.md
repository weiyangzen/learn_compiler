# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonDepITypes.h

Source group: `group-006504-edbafb01a719`
Grouped report: `Docs/researches/groups/group-006504-edbafb01a719_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonDepITypes.h`
- Purpose: generated C++ enum table for Hexagon instruction-type categories under `llvm::HexagonII`. It gives backend code a compact numeric taxonomy for instruction classes such as ALU, loads/stores, control flow, duplex, pseudo, and many CVI/vector-specific groups.
- Important symbols: `enum Type` with explicit numeric assignments like `TypeALU32_2op = 0`, `TypeLD = 36`, `TypePSEUDO = 40`, `TypeV4LDST = 48`. The explicit values matter because they form a stable contract with generated TableGen data and any code indexing/switching on these types.
- Dependencies/configuration: no includes; depends only on namespace placement and consumers that know `HexagonII::Type`. It is clearly emitted from TableGen, not hand-maintained.
- Integration role: this is the C++ side of the instruction-type metadata defined in the paired `.td` file. Backend code can use these constants for instruction classification, scheduling decisions, packetization rules, or decoder/selector logic.
- Risks: the enum is sparse (`45` and `46` are absent), so code must not assume dense contiguous ranges. Because it is generated, manual edits would be overwritten. Semantic meaning is only in names; there is no local documentation of how each type is used.
- Study notes: read this as a symbol export of backend metadata, not behavior. The main things to track are naming families: scalar ALU/control types, memory types, pseudo/subinsn/duplex, and many CVI/vector subfamilies that likely correspond to distinct Hexagon execution/resource rules elsewhere.
