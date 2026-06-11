# Research: sources/llvm-project/llvm/include/llvm/XRay/Trace.h

Source group: `group-006249-48c7769b0371`
Grouped report: `Docs/researches/groups/group-006249-48c7769b0371_research.md`

## `sources/llvm-project/llvm/include/llvm/XRay/Trace.h`
`Trace` is the container abstraction for loaded XRay trace files, pairing an `XRayFileHeader` with a vector of denormalized `XRayRecord`s. Key APIs are `loadTraceFile`, `loadTrace(DataExtractor, bool Sort)`, `getFileHeader()`, and read-only iteration over records; only the loader is friended to populate internals. Dependencies include `DataExtractor`, `Expected`, `StringRef`, and `XRayRecord.h`, so this sits between raw bytes and downstream consumers like profile generation. Risks/study notes: sorting is optional and delegated to loaders, and because `Trace` exposes only const iteration, mutation and normalization policy must happen during load.
