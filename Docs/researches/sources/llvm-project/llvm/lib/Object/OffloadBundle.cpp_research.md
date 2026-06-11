# Research: sources/llvm-project/llvm/lib/Object/OffloadBundle.cpp

Source group: `group-006369-c404fb053aeb`
Grouped report: `Docs/researches/groups/group-006369-c404fb053aeb_research.md`

## `sources/llvm-project/llvm/lib/Object/OffloadBundle.cpp`
- Purpose: read raw or compressed offload bundles, walk fat binaries, extract code objects, and compress/decompress bundle payloads.
- Important symbols: `extractOffloadBundle`, `OffloadBundleFatBin::readEntries/create/extractBundle`, `extractOffloadBundleFatBinary`, `extractCodeObject`, `extractOffloadBundleByURI`, and `CompressedOffloadBundle::{compress,decompress}` with versioned header parsing via `CompressedBundleHeader::tryParse`.
- Dependencies/integration: uses `ObjectFile`, `Archive`, IR parsing, `BinaryStreamReader`, compression backends, MD5, and `FileOutputBuffer`; works on bundle sections found in ELF/COFF objects.
- Risks: COFF fat-binary extraction is explicitly unsupported in one path; decompression verifies hashes only for verbose reporting, not as a hard failure path; version handling spans multiple header layouts and manual size accounting, so format drift is a study point.
