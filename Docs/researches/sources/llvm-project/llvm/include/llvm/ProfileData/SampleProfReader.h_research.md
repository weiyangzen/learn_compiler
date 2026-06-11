# Research: sources/llvm-project/llvm/include/llvm/ProfileData/SampleProfReader.h

Source group: `group-006229-45868fe3e6c1`
Grouped report: `Docs/researches/groups/group-006229-45868fe3e6c1_research.md`

## `sources/llvm-project/llvm/include/llvm/ProfileData/SampleProfReader.h`
Declares the full reader stack for text, raw binary, extensible binary, and GCC AFDO sample profiles, plus format documentation embedded in comments. Key APIs are `SampleProfileReader::create/read/getSamplesFor`, `SampleProfileReaderItaniumRemapper`, `SampleProfileReaderBinary` helpers for ULEB/string/name-table decoding, and `SampleProfileReaderExtBinaryBase` for section-table parsing, on-demand function loading, compression handling, symbol lists, and metadata sections. Dependencies include LLVM diagnostics, profile summaries, GCOV, discriminators, VFS, memory buffers, and `SampleProf.h`; integration role is ingestion and normalization of profiles into `SampleProfileMap`, then optional remapping and global flag propagation into `FunctionSamples`. Risks/study notes: on-demand loading relies on context-hash/offset indexes and section ordering, FS discriminator masking can materially change lookup behavior, remapping is post-read and name-map based, and `SkipFlatProf`, MD5 mode, context tables, and metadata indexing create multiple format-specific code paths worth tracing in implementation.
