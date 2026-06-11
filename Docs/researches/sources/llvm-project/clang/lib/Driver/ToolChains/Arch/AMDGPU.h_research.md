# Research: sources/llvm-project/clang/lib/Driver/ToolChains/Arch/AMDGPU.h

Source group: `group-004900-01d92cf501c3`
Grouped report: `Docs/researches/groups/group-004900-01d92cf501c3_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/Arch/AMDGPU.h`
- Purpose: declaration header for AMDGPU arch helper functions.
- Important symbols/config:
  - Declares `setArchNameInTriple` and `getAMDGPUArchCPUFromArgs`.
- Dependencies: `ToolChain`, `ArgList`, `Triple`.
- Integration role: thin arch-helper API consumed by generic toolchain code when deriving effective triples from driver args.
- Risks: the API surface is tiny, so behavior is easy to overlook even though triple mutation (`spirv64`) can materially change downstream compilation.
- Study notes: read together with `ToolChain::ComputeLLVMTriple`; that is where these helpers become relevant.
