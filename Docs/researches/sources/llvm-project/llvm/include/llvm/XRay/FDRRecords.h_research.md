# Research: sources/llvm-project/llvm/include/llvm/XRay/FDRRecords.h

Source group: `group-006248-10661c8c3b9e`
Grouped report: `Docs/researches/groups/group-006248-10661c8c3b9e_research.md`

## `sources/llvm-project/llvm/include/llvm/XRay/FDRRecords.h`
- Purpose: core type system for XRay Flight Data Recorder records, visitors, and record initialization from binary data.
- Important symbols: base `Record`, `MetadataRecord`, concrete metadata record classes (`BufferExtents`, `WallclockRecord`, `NewCPUIDRecord`, `TSCWrapRecord`, `CustomEventRecord`, `CustomEventRecordV5`, `TypedEventRecord`, `CallArgRecord`, `PIDRecord`, `NewBufferRecord`, `EndBufferRecord`), `FunctionRecord`, `RecordVisitor`, `RecordInitializer`.
- Dependencies/config: depends on `DataExtractor`, `Error`, `XRayRecord` enums/types, RTTI-style `classof`, and explicit record kind enums.
- Integration role: central ABI/data model for all XRay FDR reading, validation, printing, expansion, and writing.
- Risks: many classes expose internal parse fields as fixed-size integers, so binary-layout interpretation must be exact. `TypedEventRecord` constructor does not initialize `EventType` in the visible initializer list even though the field exists; that stands out as a header-visible defect risk.
- Study notes: `RecordInitializer` is itself a visitor, meaning parse logic is implemented by visiting pre-typed empty record instances and filling them from a `DataExtractor`.
