# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBTypes.h

Source group: `group-006188-f96ba95e0760`
Grouped report: `Docs/researches/groups/group-006188-f96ba95e0760_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBTypes.h`
Central public PDB type system header. It defines symbol ids, enum aliases for reader types, table types, search flags, checksum/machine/lang/calling-convention/data-kind/symbol-kind/location/UDT/builtin/member-access enums, `VersionInfo`, and the `Variant` value container with numeric conversion helpers and custom string ownership. Dependencies include CodeView enums, raw PDB structs, `APFloat`/`APSInt`, and child-enumerator aliases. Integration-wise nearly every PDB API includes this header. Risk/study note: `Variant` manually manages `char*` storage and copies unions by value, so string ownership correctness is critical.
