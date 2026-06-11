# Research: sources/llvm-project/llvm/include/llvm/XRay/YAMLXRayRecord.h

Source group: `group-006249-48c7769b0371`
Grouped report: `Docs/researches/groups/group-006249-48c7769b0371_research.md`

## `sources/llvm-project/llvm/include/llvm/XRay/YAMLXRayRecord.h`
This header adds YAML-facing mirror structs for XRay file headers, records, and full traces, plus LLVM YAML trait specializations. Important symbols are `YAMLXRayFileHeader`, `YAMLXRayRecord`, `YAMLXRayTrace`, enum serialization for `RecordTypes`, and mapping traits defining required versus optional fields. Dependencies are `YAMLTraits.h` and `XRayRecord.h`; integration-wise this is the bridge for text interchange/debugging of XRay traces. Risks/study notes: YAML field names are part of the external format contract, optional defaults like thread/process IDs default to zero, and the YAML schema includes a `Function` string not present in raw `XRayRecord`, implying higher-level annotation rather than raw fidelity.
