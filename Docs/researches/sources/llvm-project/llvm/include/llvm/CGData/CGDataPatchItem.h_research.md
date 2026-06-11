# Research: sources/llvm-project/llvm/include/llvm/CGData/CGDataPatchItem.h

Source group: `group-006168-ec7fd2703b6a`
Grouped report: `Docs/researches/groups/group-006168-ec7fd2703b6a_research.md`

## `sources/llvm-project/llvm/include/llvm/CGData/CGDataPatchItem.h`
- Purpose: describes deferred binary patching of serialized codegen-data streams.
- Important symbols: `CGDataPatchItem` fields `Pos` and `D`; constructor copies `N` `uint64_t` words into `SmallVector`.
- Dependencies/integration: consumed by `CGDataOStream::patch` and stable-function-map serialization.
- Risks/study notes: patch unit is 64-bit words, so format writers must keep offsets and widths consistent with final stream layout.
