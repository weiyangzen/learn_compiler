# Research: sources/llvm-project/clang/lib/Driver/ToolChains/AIX.h

Source group: `group-004900-01d92cf501c3`
Grouped report: `Docs/researches/groups/group-004900-01d92cf501c3_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/AIX.h`
- Purpose: declaration surface for the AIX toolchain and its direct assembler/linker tools.
- Important symbols/config:
  - `tools::aix::Assembler` and `tools::aix::Linker` are thin `Tool` subclasses exposing `ConstructJob`.
  - `toolchains::AIX` overrides PIC defaults, native LLVM support, system/C++ include setup, file path lib handling, C++ stdlib linking, target options, profile runtime libs, DWARF version (`3`), debugger tuning (`DBX`), and suppresses arch-specific lib paths.
  - `parseInlineAsmUsingAsmParser()` is runtime-configured via the constructor.
- Dependencies: base `Tool` and `ToolChain` interfaces; no standalone logic beyond the override contract.
- Integration role: defines exactly which extension points AIX customizes relative to generic ELF-ish behavior.
- Risks: header promises a fairly large override surface; behavior drift between declaration intent and `AIX.cpp` implementation would matter because defaults from `ToolChain` are often wrong for AIX.
- Study notes: use this file as an index to AIX-specific hooks before diving into `AIX.cpp`.
