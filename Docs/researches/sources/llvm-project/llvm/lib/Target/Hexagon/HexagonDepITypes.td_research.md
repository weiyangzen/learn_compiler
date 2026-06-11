# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonDepITypes.td

Source group: `group-006504-edbafb01a719`
Grouped report: `Docs/researches/groups/group-006504-edbafb01a719_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonDepITypes.td`
- Purpose: generated TableGen source that defines the instruction-type universe feeding the C++ enum/header generation.
- Important symbols/configuration: `class IType<bits<7> t> { bits<7> Value = t; }` is the central schema. Each `def Type... : IType<N>;` binds a symbolic type name to a 7-bit value. The numeric assignments match the header exactly, including gaps before `TypeV2LDST = 47` and `TypeV4LDST = 48`.
- Dependencies: pure TableGen content; meant to be consumed by LLVM’s TableGen pipeline, not by C++ directly. It relies on downstream generators or records readers that interpret `Value`.
- Integration role: this is the source of truth for Hexagon instruction-type identifiers. Other TableGen instruction definitions can reference these `Type...` defs, and generated backend artifacts then expose/use the corresponding numeric values.
- Risks: because the values are explicit rather than inferred, accidental renumbering would be a compatibility hazard for generated consumers. The file has no comments beyond the generated banner, so meaning must be recovered from naming conventions or other backend files.
- Study notes: the file is useful for mapping type names to numeric IDs and for confirming that the header is machine-generated from TableGen. When tracing a specific instruction class, this file tells you the identifier vocabulary but not the operational semantics.
