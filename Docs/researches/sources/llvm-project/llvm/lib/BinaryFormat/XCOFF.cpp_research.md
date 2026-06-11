# Research: sources/llvm-project/llvm/lib/BinaryFormat/XCOFF.cpp

Source group: `group-006264-23e55c3ce52b`
Grouped report: `Docs/researches/groups/group-006264-23e55c3ce52b_research.md`

## `sources/llvm-project/llvm/lib/BinaryFormat/XCOFF.cpp`
- Purpose: XCOFF stringification and traceback/CPU helper logic for AIX/PowerPC object metadata.
- Important symbols: `getMappingClassString`, `getRelocationTypeString`, `getNameForTracebackTableLanguageId`, `getCpuID`, `getTCPUString`, `parseParmsType`, `getExtendedTBTableFlagString`, `parseParmsTypeWithVecInfo`, `parseVectorParmsType`.
- Dependencies: `XCOFF.h`, `PPCTargetParser`, `StringSwitch`, `Error` utilities.
- Integration role: used by XCOFF assemblers, readers, and dumpers to decode traceback tables and architecture identifiers.
- Risks: parameter-type parsers encode ABI-specific bitfield assumptions and reject mismatched counts; some mappings intentionally coalesce many CPU names to common IDs; unknown enums often stringify as `"Unknown"`/`"INVALID"` rather than erroring.
- Study notes: the traceback parameter parsing functions are especially ABI-relevant and worth reading alongside the bitmask constants in `TracebackTable`.
