# Research: sources/llvm-project/clang/lib/Driver/ToolChains/SPIRV.h

Source group: `group-004906-0c926897d96d`
Grouped report: `Docs/researches/groups/group-004906-0c926897d96d_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/SPIRV.h`
- Purpose: declares SPIR-V helper functions, tool classes, and `SPIRVToolChain`.
- Important symbols: `SPIRV::Translator`, `SPIRV::Assembler`, `SPIRV::Linker`, `SPIRVToolChain`.
- Dependencies: generic `Tool`/`ToolChain`.
- Integration role: sets integrated assembler/backend defaults, disables profiling/PIC/PIE, and exposes custom tool selection for assemble/link actions.
- Risks: `NativeLLVMSupport` is a cached policy bit rather than capability probing of installed tools.
- Study notes: pairs with `.cpp`; header emphasizes that SPIR-V mostly customizes the back-end tool flow, not system headers/libs.
