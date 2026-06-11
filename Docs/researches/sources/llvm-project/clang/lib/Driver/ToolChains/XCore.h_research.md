# Research: sources/llvm-project/clang/lib/Driver/ToolChains/XCore.h

Source group: `group-004906-0c926897d96d`
Grouped report: `Docs/researches/groups/group-004906-0c926897d96d_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/XCore.h`
- Purpose: declares XCore assembler/linker tools and the XCore toolchain defaults.
- Important symbols: `tools::XCore::Assembler`, `tools::XCore::Linker`, `XCoreToolChain`.
- Dependencies: `ToolChain`.
- Integration role: disables integrated assembler by default, disables PIC/PIE/profiling/blocks runtime, and exposes header/target-option/C++-stdlib hooks that match the `xcc`-delegation model.
- Risks: empty `AddCXXStdlibLibArgs` is intentional but easy to misread if one expects normal driver-managed C++ linkage.
- Study notes: header reinforces that XCore’s compile pipeline is split: Clang for cc1, `xcc` for assemble/link.
