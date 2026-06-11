# Research: sources/llvm-project/llvm/include/llvm/XRay/FDRTraceExpander.h

Source group: `group-006248-10661c8c3b9e`
Grouped report: `Docs/researches/groups/group-006248-10661c8c3b9e_research.md`

## `sources/llvm-project/llvm/include/llvm/XRay/FDRTraceExpander.h`
- Purpose: `RecordVisitor` that reconstructs `XRayRecord` entries from streamed FDR records.
- Important symbols: `TraceExpander`, callback `function_ref<void(const XRayRecord &)>`, state fields (`PID`, `TID`, `BaseTSC`, `CPUId`, `LogVersion`, `BuildingRecord`, `IgnoringRecords`), `flush`.
- Dependencies/config: depends on FDR record model and `XRayRecord`.
- Integration role: semantic expansion layer from compact FDR encoding to generic XRay trace records.
- Risks: stateful streaming design requires `flush()` after the last record to emit the final pending record. Incorrect handling of `IgnoringRecords` or log-version differences could silently drop data.
- Study notes: this class bridges metadata and function records into fully populated trace events via incremental state accumulation.
