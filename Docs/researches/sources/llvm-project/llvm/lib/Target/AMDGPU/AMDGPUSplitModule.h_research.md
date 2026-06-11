# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUSplitModule.h

Source group: `group-006443-fab085a3de21`
Grouped report: `Docs/researches/groups/group-006443-fab085a3de21_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUSplitModule.h`
- Purpose: declares the new-PM `AMDGPUSplitModulePass` interface.
- Important symbols: constructor takes partition count `N` and a `ModuleCreationCallback` receiving each produced `std::unique_ptr<Module>`.
- Dependencies: `OptionalPassInfoMixin`, `function_ref`, and `Module` ownership utilities.
- Integration role: adapter layer exposing the splitter to the pass pipeline; actual algorithm lives entirely in the `.cpp`.
- Risks: callback-based API means ownership/consumption policy is outside the pass; the header itself does not enforce how many non-empty modules will actually be emitted.
- Study notes: minimal surface area; almost all interesting behavior is implementation-side.
