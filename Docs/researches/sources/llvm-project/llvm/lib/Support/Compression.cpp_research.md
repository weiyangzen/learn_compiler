# Research: sources/llvm-project/llvm/lib/Support/Compression.cpp

Source group: `group-006386-663f1cbf0b47`
Grouped report: `Docs/researches/groups/group-006386-663f1cbf0b47_research.md`

## `sources/llvm-project/llvm/lib/Support/Compression.cpp`
- Purpose: dispatch layer for LLVM compression/decompression over zlib and zstd, with compile-time feature gating.
- Important symbols/config: `compression::Format`, `Params`, `getReasonIfUnsupported`, `compress`, `decompress`, `zlib::*`, `zstd::*`, `LLVM_ENABLE_ZLIB`, `LLVM_ENABLE_ZSTD`.
- Dependencies: optional external libs `zlib.h` and `zstd.h`, plus LLVM `Error`/`StringError` reporting and `__msan_unpoison` sanitizer integration.
- Integration role: gives higher layers a uniform API for debug-section or object-file compression without exposing backend library details.
- Risks: unavailable backends become `llvm_unreachable` if called directly through backend namespaces; zstd compression reports many failures as `report_bad_alloc_error`, which is broader than OOM; decompression requires caller-supplied expected uncompressed size.
- Study notes: top-level `compression::*` is the safer entrypoint; `DebugCompressionType` is normalized through `formatFor(T)` before backend dispatch.
