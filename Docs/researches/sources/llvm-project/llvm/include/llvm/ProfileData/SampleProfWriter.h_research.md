# Research: sources/llvm-project/llvm/include/llvm/ProfileData/SampleProfWriter.h

Source group: `group-006229-45868fe3e6c1`
Grouped report: `Docs/researches/groups/group-006229-45868fe3e6c1_research.md`

## `sources/llvm-project/llvm/include/llvm/ProfileData/SampleProfWriter.h`
Provides the symmetric writer side for text, raw binary, and extensible binary sample profiles, including size-limited writing and function-pruning strategies. Important pieces are `SampleProfileWriter`, `DefaultFunctionPruningStrategy`, `SampleProfileWriterText`, `SampleProfileWriterBinary`, `SampleProfileWriterExtBinaryBase`, and the section-layout tables (`DefaultLayout`, `CtxSplitLayout`) that define ext-binary section ordering/duplication. Dependencies are `SampleProf.h`, profile summaries, `raw_ostream`, and `MapVector`; integration role is serializing `SampleProfileMap` while computing summaries, name/context tables, metadata, optional MD5 encoding, profile symbol lists, section compression, and context-split organization for ThinLTO. Risks/study notes: writer behavior depends on format-global flags and section flags, context-split layout duplicates `SecFuncOffsetTable`/`SecLBRProfile` entries with semantic meaning, compression swaps streams internally, and size-limited pruning is heuristic rather than exact because final size is compression-sensitive.
