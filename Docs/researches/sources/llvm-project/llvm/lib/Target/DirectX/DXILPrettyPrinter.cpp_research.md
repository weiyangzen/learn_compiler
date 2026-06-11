# Research: sources/llvm-project/llvm/lib/Target/DirectX/DXILPrettyPrinter.cpp

Source group: `group-006499-a092816906e2`
Grouped report: `Docs/researches/groups/group-006499-a092816906e2_research.md`

## `sources/llvm-project/llvm/lib/Target/DirectX/DXILPrettyPrinter.cpp`
- Purpose: prints analyzed DXIL resource bindings as textual comments that resemble DXC-style resource tables.
- Important symbols: formatting helpers `getRCName`, `getRCPrefix`, `getFormatName`, `getTextureDimName`, formatter adapters `FormatResourceDimension`, `FormatBindingID`, `FormatBindingLocation`, `FormatBindingSize`, and `prettyPrintResources`.
- Dependencies: depends on `DXILResourceAnalysis`, `DXILResourceTypeAnalysis`, `FormatVariadic`, and pass infrastructure.
- Integration role: diagnostic/assembly-printing aid rather than transformation; exposes resource analysis results in a readable, DXIL-oriented layout.
- Risks: several enum switches use `llvm_unreachable`, so unsupported or newly added resource kinds/element types will crash rather than degrade; ordering is current `DRM` iteration order, not explicitly sorted.
- Study notes: output columns encode class, format, dimension, logical binding id (`T/U/CB/S + RecordID`), HLSL binding location, and count/unboundedness, so it is useful for checking resource analysis results quickly.
