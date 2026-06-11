# Research: sources/llvm-project/llvm/include/llvm/CGData/CodeGenDataReader.h

Source group: `group-006168-ec7fd2703b6a`
Grouped report: `Docs/researches/groups/group-006168-ec7fd2703b6a_research.md`

## `sources/llvm-project/llvm/include/llvm/CGData/CodeGenDataReader.h`
- Purpose: abstract reader API plus binary/text reader implementations for codegen-data files and embedded object-file sections.
- Important symbols: base `CodeGenDataReader` with `read`, version/kind queries, release helpers, factory `create`, and `mergeFromObjectFile`; `IndexedCodeGenDataReader` for indexed binary format; `TextCodeGenDataReader` for YAML-like test format; global option `IndexedCodeGenDataLazyLoading`.
- Dependencies/integration: depends on `CodeGenData`, record types, command-line flags, VFS, object files, and memory buffers; feeds merged/published structures back into codegen workflows.
- Risks/study notes: error state is retained in `LastError`/`LastErrorMsg`; text and binary readers both expose only declared kind bits, not guaranteed payload presence; lazy loading is relevant for stable-function-map scalability.
