# Research: sources/llvm-project/clang/lib/Driver/ToolChains/Hexagon.h

Source group: `group-004905-ae111566f0a8`
Grouped report: `Docs/researches/groups/group-004905-ae111566f0a8_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/Hexagon.h`
- Purpose: declares Hexagon assembler/linker tools, target-feature helper, and `HexagonToolChain`.
- Important symbols:
  - `tools::hexagon::Assembler`, `tools::hexagon::Linker`, `getHexagonTargetFeatures()`.
  - `HexagonToolChain` overrides include target options, include paths, linker choice, runtime/unwind/C++ stdlib policy, sysroot and library path helpers, optimization-level query, and CPU/HVX helpers.
  - Default linker: `ld.lld` for musl, otherwise `hexagon-link`.
- Dependencies: `Linux.h`, `Tool.h`, `ToolChain.h`, optional/string utilities.
- Integration role: codifies the Hexagon-specific driver API surface and shows how much policy sits above generic Linux behavior.
- Risks: the API surface is broad; callers depend on many Hexagon-only helpers (`GetTargetCPUVersion`, `GetHVXVersion`, `getSmallDataThreshold`) being kept consistent with option parsing.
- Study notes: this header is the map for all Hexagon customization points; the `.cpp` fills in substantial policy behind nearly every declaration.
