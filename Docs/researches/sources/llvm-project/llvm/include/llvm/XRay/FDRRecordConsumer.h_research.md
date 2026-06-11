# Research: sources/llvm-project/llvm/include/llvm/XRay/FDRRecordConsumer.h

Source group: `group-006248-10661c8c3b9e`
Grouped report: `Docs/researches/groups/group-006248-10661c8c3b9e_research.md`

## `sources/llvm-project/llvm/include/llvm/XRay/FDRRecordConsumer.h`
- Purpose: consumer-side abstractions for receiving decoded FDR `Record`s.
- Important symbols: abstract `RecordConsumer`, `LogBuilderConsumer`, `PipelineConsumer`.
- Dependencies/config: uses `RecordVisitor` pipeline semantics and unique ownership of `Record`.
- Integration role: sink side of producer/consumer pipelines; either accumulates records or fans them out to visitors.
- Risks: `PipelineConsumer` consumes a `unique_ptr<Record>` but only stores raw visitor pointers, so visitor lifetime is external. Order of visitors is semantically significant.
- Study notes: this header is the glue between record production and visitor-based analysis.
