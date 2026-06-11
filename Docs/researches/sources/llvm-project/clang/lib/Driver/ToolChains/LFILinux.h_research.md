# Research: sources/llvm-project/clang/lib/Driver/ToolChains/LFILinux.h

Source group: `group-004905-ae111566f0a8`
Grouped report: `Docs/researches/groups/group-004905-ae111566f0a8_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/LFILinux.h`
- Purpose: declares the lightweight `LFILinux` specialization.
- Important symbols/config:
  - Constructor pushes linker extras `-z separate-code`.
  - Overrides default C++ stdlib type and stdlib library args.
- Dependencies: `Linux.h`.
- Integration role: models LFI as “Linux plus linker hardening plus custom C++ runtime composition”.
- Risks: the constructor mutates `ExtraOpts` immediately, so all links inherit `-z separate-code`.
- Study notes: almost no independent behavior exists outside the constructor and the two stdlib overrides.
