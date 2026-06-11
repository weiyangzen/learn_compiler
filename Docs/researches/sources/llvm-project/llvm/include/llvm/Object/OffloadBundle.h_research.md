# Research: sources/llvm-project/llvm/include/llvm/Object/OffloadBundle.h

Source group: `group-006225-a593dc9a1d0b`
Grouped report: `Docs/researches/groups/group-006225-a593dc9a1d0b_research.md`

## `sources/llvm-project/llvm/include/llvm/Object/OffloadBundle.h`
- Purpose: declares the older/parallel “clang-offload-bundler” fat-bundle format, including optional compressed wrapper handling.
- Important symbols: `CompressedOffloadBundle` and `CompressedBundleHeader`, `OffloadBundleEntry`, `OffloadBundleFatBin`, `OffloadBundleURI`, extraction helpers such as `extractOffloadBundleFatBinary`, `extractCodeObject`, `extractOffloadBundleByURI`.
- Dependencies/integration: depends on `Binary`, `ObjectFile`, compression support, and `MemoryBuffer`; integrates with object files by extracting bundle payloads from sections or URIs.
- Risks/study notes: there are two layers of format here: compressed container and bundle table. URI parsing is manual and memory-URI support is intentionally missing. Compare this API against `OffloadBinary.h` to avoid conflating the two embedding schemes.
