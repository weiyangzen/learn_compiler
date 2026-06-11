# Research: sources/llvm-project/llvm/include/llvm/XRay/XRayRecord.h

Source group: `group-006249-48c7769b0371`
Grouped report: `Docs/researches/groups/group-006249-48c7769b0371_research.md`

## `sources/llvm-project/llvm/include/llvm/XRay/XRayRecord.h`
This file defines the in-memory schema for XRay traces: `XRayFileHeader`, `RecordTypes`, and `XRayRecord`. The header carries version/type/TSC metadata plus a 16-byte `FreeFormData` field whose meaning depends on trace format, while `XRayRecord` stores denormalized event data such as `FuncId`, `TSC`, thread/process IDs, args, and arbitrary event payload bytes. It depends only on basic STL types, making it a low-level shared data model used by loaders, YAML adapters, and analysis tools. Risks/study notes: comments note the schema must track compiler-rt evolution, so ABI/format drift is the main hazard; `RecordType` and `Type` have distinct meanings and are easy to confuse.
