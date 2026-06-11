# Research: sources/llvm-project/clang/lib/Driver/ToolChains/Arch/AMDGPU.cpp

Source group: `group-004900-01d92cf501c3`
Grouped report: `Docs/researches/groups/group-004900-01d92cf501c3_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/Arch/AMDGPU.cpp`
- Purpose: minimal AMDGPU arch helper implementation for triple adjustment based on `-mcpu`.
- Important symbols/config:
  - `AMDGPU::getAMDGPUArchCPUFromArgs` currently only extracts `-mcpu=`.
  - `AMDGPU::setArchNameInTriple` recognizes a special case: `-mcpu=amdgcnspirv` mutates the triple arch to `spirv64`.
- Dependencies: `Driver`, `ArgList`, `Triple`, option parsing.
- Integration role: used by generic toolchain triple computation (`ToolChain::ComputeLLVMTriple`) to map AMDGPU command-line state into the effective triple.
- Risks:
  - Extremely narrow behavior: only `amdgcnspirv` changes the triple, so other AMDGPU target-ID complexity lives elsewhere.
  - `InputType` is accepted but unused here, which suggests future expansion or interface consistency rather than current behavior.
- Study notes: this file is deliberately small; the substantive AMDGPU logic is in `ToolChains/AMDGPU.cpp`, while this file only handles triple rewriting.
