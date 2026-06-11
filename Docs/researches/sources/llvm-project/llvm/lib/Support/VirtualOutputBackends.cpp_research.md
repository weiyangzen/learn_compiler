# Research: sources/llvm-project/llvm/lib/Support/VirtualOutputBackends.cpp

Source group: `group-006392-6ce86104e804`
Grouped report: `Docs/researches/groups/group-006392-6ce86104e804_research.md`

## `sources/llvm-project/llvm/lib/Support/VirtualOutputBackends.cpp`
- Purpose: implements concrete output backends: null sink, filtering proxy, mirroring proxy, and on-disk output with temp-file/atomic-write behavior.
- Important symbols/config: `makeNullOutputBackend`, `makeFilteringOutputBackend`, `makeMirroringOutputBackend`, `OnDiskOutputBackend::OutputSettings`, `applySettings`, `OnDiskOutputFile::{initializeFile,initializeStream,keep,discard}`; `OutputConfig` controls text/CRLF, append, atomic write, remove-on-signal, create-directories, and only-if-different.
- Dependencies/integration/risks/study notes: uses `sys::fs`, `IOSandbox`, `LockFileManager`, `MemoryBuffer`, `Process`, and signal cleanup; append mode serializes via file locks and atomic mode uses temp files plus rename/copy fallback; visible risks include complicated cleanup/error paths and a likely bug in `MirroringOutput` where `PreferredBufferSize` takes `std::max(F1->..., F1->...)`, ignoring `F2`.
