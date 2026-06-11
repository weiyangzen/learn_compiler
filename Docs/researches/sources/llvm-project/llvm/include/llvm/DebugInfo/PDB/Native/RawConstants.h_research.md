# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/RawConstants.h

Source group: `group-006188-f96ba95e0760`
Grouped report: `Docs/researches/groups/group-006188-f96ba95e0760_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/RawConstants.h`
Central constants/enums for raw PDB/MSF parsing and emission. It defines stream indices, version stamps (`PdbRaw_*Ver`), feature flags, debug-header kinds, and `OMFSegDescFlags` with LLVM bitmask support. Dependencies are light: `BitmaskEnum` and CodeView basics. Integration-wise these constants parameterize almost every raw reader/writer. Risk/study note: numeric values are part of on-disk ABI and must remain exact.
