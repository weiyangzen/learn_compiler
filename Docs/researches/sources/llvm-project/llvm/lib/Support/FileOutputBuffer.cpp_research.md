# Research: sources/llvm-project/llvm/lib/Support/FileOutputBuffer.cpp

Source group: `group-006387-4405701fe0bf`
Grouped report: `Docs/researches/groups/group-006387-4405701fe0bf_research.md`

## `sources/llvm-project/llvm/lib/Support/FileOutputBuffer.cpp`
- Purpose/integration: provides writable buffers that commit atomically to disk or, when needed, stage purely in memory.
- Key symbols/deps/risks/study notes: `OnDiskBuffer` writes through a temp file plus `mapped_file_region`, `commit()` unmaps then `Temp.keep(FinalPath)`; `InMemoryBuffer` holds `OwningMemoryBlock` and writes on `commit()`, also supporting `"-"` to stdout. `FileOutputBuffer::create()` chooses mode from flags, file type, and size; notable quirk is `F_mmap` causing the in-memory path despite the name, and special files intentionally bypass rename-based atomic replacement.
