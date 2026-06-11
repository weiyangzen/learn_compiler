# Research: sources/llvm-project/llvm/include/llvm/CGData/CodeGenDataWriter.h

Source group: `group-006168-ec7fd2703b6a`
Grouped report: `Docs/researches/groups/group-006168-ec7fd2703b6a_research.md`

## `sources/llvm-project/llvm/include/llvm/CGData/CodeGenDataWriter.h`
- Purpose: serialization API for binary and text codegen-data output, with patchable stream abstraction.
- Important symbols: `CGDataOStream` wraps `raw_fd_ostream`, `raw_string_ostream`, or `raw_svector_ostream`, exposes endian writes and `patch`; `CodeGenDataWriter` accumulates `OutlinedHashTreeRecord` and `StableFunctionMapRecord`, writes headers and payloads.
- Dependencies/integration: relies on patch items, record serializers, and little-endian stream writing; used by tooling and backend emission paths.
- Risks/study notes: `patch` is only valid after all data is written/flushed; header offsets are stored as writer state, so write ordering matters.
