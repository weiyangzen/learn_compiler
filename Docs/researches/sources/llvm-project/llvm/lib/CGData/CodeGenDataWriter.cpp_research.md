# Research: sources/llvm-project/llvm/lib/CGData/CodeGenDataWriter.cpp

Source group: `group-006268-2def6c5f0b20`
Grouped report: `Docs/researches/groups/group-006268-2def6c5f0b20_research.md`

## `sources/llvm-project/llvm/lib/CGData/CodeGenDataWriter.cpp`
Serializes CGData back out in indexed binary or text/YAML form, with `CGDataOStream::patch` providing back-patching over fd, string, or small-vector streams and `CodeGenDataWriter::writeImpl` reserving header offsets before writing records. Important symbols are `writeHeader`, `writeText`, `addRecord(OutlinedHashTreeRecord)`, and `addRecord(StableFunctionMapRecord)`; integration is the mirror of the reader and the producer for custom object sections or standalone `.cgdata`. Risks/study notes: the file format depends on little-endian patched offsets and careful stream-position handling, so format changes must update both patch layout and header versioning consistently.
