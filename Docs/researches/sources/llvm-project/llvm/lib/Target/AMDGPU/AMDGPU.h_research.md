# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPU.h

Source group: `group-006429-e4d07297ba6c`
Grouped report: `Docs/researches/groups/group-006429-e4d07297ba6c_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPU.h`
Purpose: umbrella AMDGPU backend header that declares pass factories/IDs for both legacy and new pass managers and exposes a core address-space alias helper. Important symbols: the long list of `create*Pass` / `initialize*Pass` entry points, pass wrapper structs like `AMDGPUAlwaysInlinePass`, `AMDGPUAttributorPass`, and `AMDGPU::addrspacesMayAlias`; dependencies include pass-manager headers and `llvm/Support/AMDGPUAddrSpace.h`. Integration/risk/study notes: this is the main inter-pass API surface; the most behavior-heavy inline code is the `addrspacesMayAlias` matrix, which must stay consistent with AMDGPU address-space numbering.
