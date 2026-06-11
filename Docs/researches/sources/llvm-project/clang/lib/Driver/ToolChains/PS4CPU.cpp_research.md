# Research: sources/llvm-project/clang/lib/Driver/ToolChains/PS4CPU.cpp

Source group: `group-004906-0c926897d96d`
Grouped report: `Docs/researches/groups/group-004906-0c926897d96d_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/PS4CPU.cpp`
- Purpose: implements PlayStation 4/5 toolchains, including SDK discovery, platform-specific linker invocation, sanitizer/profile runtime selection, and PS-specific visibility/codegen defaults.
- Important symbols: `tools::PScpu::addProfileRTArgs`, `tools::PScpu::Assembler::ConstructJob`, `PS4cpu::Linker::ConstructJob`, `PS5cpu::Linker::ConstructJob`, `PS4PS5Base` ctor, `addClangTargetOptions`, `PS4CPU::addSanitizerArgs`, `PS5CPU::addSanitizerArgs`.
- Dependencies: generic ELF driver helpers, sanitizer/LTO helpers, environment variables `SCE_ORBIS_SDK_DIR` and `SCE_PROSPERO_SDK_DIR`, filesystem/path checks.
- Integration role: discovers SDK roots, sets header/lib roots, constructs `orbis-*` or `prospero-*` tool invocations, injects PS-specific linker scripts, build-id, page sizes, JMC/LTO plugin opts, and platform runtime libraries/stubs.
- Risks: very SDK-layout-sensitive; PS4 and PS5 semantics diverge significantly; linker flag sequences encode platform loader/debugger expectations, so reordering or omission can break produced binaries.
- Study notes: separate PS4 vs PS5 linker paths carefully; PS5 is far more ELF/lld-like, while PS4 leans on target linker defaults and legacy APIs.
