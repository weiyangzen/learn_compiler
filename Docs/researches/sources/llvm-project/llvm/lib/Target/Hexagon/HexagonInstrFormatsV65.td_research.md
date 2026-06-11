# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonInstrFormatsV65.td

Source group: `group-006511-37c11ba82aaf`
Grouped report: `Docs/researches/groups/group-006511-37c11ba82aaf_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonInstrFormatsV65.td`
- Purpose: adds a version-specific instruction-format class for CVI gather temporary-load resources without defining opcode bits.
- Important symbols/configuration: `CVI_GATHER_TMP_LD_Resource_NoOpcode` derives from `InstHexagon` and fixes the instruction `Type` to `TypeCVI_GATHER`, with default itinerary `CVI_GATHER_PSEUDO`. Because it is a `*NoOpcode` class, it contributes metadata/shape rather than a concrete encoding.
- Dependencies: inherits all `InstHexagon` flag/layout behavior from `HexagonInstrFormats.td`; depends on the existence of `TypeCVI_GATHER` and `CVI_GATHER_PSEUDO`.
- Integration role: this file is pulled in by the main format-definition file and serves as the V65-specific extension point for gather-format instruction classes.
- Risks and study notes: the file is intentionally minimal, so most behavior is inherited rather than visible here. The comment says “describes the Hexagon V60 instruction classes” despite the V65 filename, which is a small documentation-drift risk. Since no opcode container is mixed in, any concrete instruction definition using this class must supply encoding elsewhere.
