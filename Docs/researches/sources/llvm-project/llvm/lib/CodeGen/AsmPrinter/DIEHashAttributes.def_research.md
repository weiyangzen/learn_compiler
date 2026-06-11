# Research: sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/DIEHashAttributes.def

Source group: `group-006270-9b65b0e1e917`
Grouped report: `Docs/researches/groups/group-006270-9b65b0e1e917_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/DIEHashAttributes.def`
- Purpose: single source of truth for the ordered list of DWARF attributes that participate in DIE hashing.
- Important content:
  - Macro list includes name/type/linkage plus many layout/semantic attributes such as `DW_AT_byte_size`, `DW_AT_location`, `DW_AT_type`, `DW_AT_linkage_name`.
- Dependencies:
  - Included by both `DIEHash.h` and `DIEHash.cpp` with different macro definitions to generate storage and ordered hashing code.
- Integration role:
  - Controls hash stability: reordering, adding, or removing entries changes the normalized digest algorithm.
- Risks / edge cases:
  - Missing an attribute here means it is ignored for signatures even if present in DIEs.
  - Because this is macro-driven, accidental duplication or ordering mistakes silently alter behavior at compile time.
- Study notes:
  - Treat as policy, not data: it defines the semantic projection of a DIE that the hash algorithm considers significant.
