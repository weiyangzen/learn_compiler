# Research: sources/llvm-project/clang/lib/Driver/ToolChains/PS4CPU.h

Source group: `group-004906-0c926897d96d`
Grouped report: `Docs/researches/groups/group-004906-0c926897d96d_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/PS4CPU.h`
- Purpose: declares shared PS4/PS5 tool abstractions plus platform-specific toolchain classes.
- Important symbols: `tools::PScpu`, `tools::PS4cpu::Linker`, `tools::PS5cpu::Linker`, `toolchains::PS4PS5Base`, `PS4CPU`, `PS5CPU`.
- Dependencies: `Generic_ELF`, `LangOptions`, driver/tool abstractions.
- Integration role: centralizes shared defaults like strong SSP, SCE debugger tuning, PIC default, denormal mode, and abstract hooks for linker name qualification, sanitizer library naming, and profile runtime naming.
- Risks: many platform contracts are virtual and must stay consistent between header and `.cpp`; incorrect SDK-root-derived search paths will affect all downstream behavior.
- Study notes: the header is the best high-level map of what is common between PS4/PS5 and what is target-specific.
