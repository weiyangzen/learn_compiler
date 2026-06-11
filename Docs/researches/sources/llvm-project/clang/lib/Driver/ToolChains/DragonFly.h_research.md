# Research: sources/llvm-project/clang/lib/Driver/ToolChains/DragonFly.h

Source group: `group-004903-6b3b5898a43b`
Grouped report: `Docs/researches/groups/group-004903-6b3b5898a43b_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/DragonFly.h`
- Purpose: declaration surface for the DragonFly toolchain and its assembler/linker tool wrappers.
- Important symbols/config:
  - `tools::dragonfly::Assembler` and `Linker` are final tool classes with `ConstructJob` overrides.
  - `toolchains::DragonFly` derives from `Generic_ELF`, overrides `IsMathErrnoDefault`, system include handling, libstdc++ include discovery, and tool builders.
- Dependencies visible here:
  - `Gnu.h` supplies the ELF/GNU toolchain base behavior.
  - Standard Clang `Tool`/`ToolChain` APIs.
- Integration role:
  - Thin declaration layer: most platform behavior comes from `Generic_ELF`, with this class injecting DragonFly-specific include paths and tool implementations.
- Risks:
  - Minimal surface means platform-specific behavior is concentrated elsewhere; if `Generic_ELF` changes assumptions, DragonFly may inherit unintended behavior.
- Study notes:
  - Best read together with `DragonFly.cpp`; the header mostly shows which hooks are customized versus inherited.
