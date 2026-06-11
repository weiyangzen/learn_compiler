# Research: sources/llvm-project/llvm/lib/BinaryFormat/Magic.cpp

Source group: `group-006264-23e55c3ce52b`
Grouped report: `Docs/researches/groups/group-006264-23e55c3ce52b_research.md`

## `sources/llvm-project/llvm/lib/BinaryFormat/Magic.cpp`
- Purpose: file-type sniffing from leading bytes or a file path, returning `file_magic`.
- Important symbols: local `startswith`, overloaded `identify_magic(StringRef)` and `identify_magic(const Twine&, file_magic&)`.
- Dependencies: binary format headers for COFF/Mach-O constants, endian helpers, `MemoryBuffer`, platform `unistd.h`/`io.h`.
- Integration role: common front door for format auto-detection used across object/bitcode/archive tooling.
- Risks: heuristics are intentionally shallow and prefix-based; some formats overlap and require extra disambiguation; unsupported or truncated inputs return `unknown`; Mach-O `type` extraction appears byte-assembled manually, so correctness depends on exact header layout assumptions.
- Study notes: recognizes LLVM-specific artifacts too: bitcode, clang AST, offload bundles/binaries, DXBC, TAPI, PDB, minidump, SPIR-V, Wasm, XCOFF.
