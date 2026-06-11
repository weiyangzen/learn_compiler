# Research: sources/llvm-project/llvm/lib/Object/Decompressor.cpp

Source group: `group-006367-709329f314cc`
Grouped report: `Docs/researches/groups/group-006367-709329f314cc_research.md`

## `sources/llvm-project/llvm/lib/Object/Decompressor.cpp`
- Purpose: small utility for ELF compressed sections; reads the ELF compression header, records decompressed size/algorithm, and performs decompression.
- Important symbols/config: factory `Decompressor::create`, header parser `consumeCompressedHeader`, and `decompress`; supported formats are `ELFCOMPRESS_ZLIB` and `ELFCOMPRESS_ZSTD`, mapped to `DebugCompressionType`.
- Dependencies/integration: uses `ELF::Elf32_Chdr`/`Elf64_Chdr`, `DataExtractor`, endian-aware reads, and `llvm::compression`; consumed by ELF code when reading compressed metadata sections.
- Risks/study notes: scope is intentionally narrow and assumes the caller already identified a compressed ELF section; failure points are short headers, unsupported compression kinds, or build-time lack of compressor support reported through `getReasonIfUnsupported`.
