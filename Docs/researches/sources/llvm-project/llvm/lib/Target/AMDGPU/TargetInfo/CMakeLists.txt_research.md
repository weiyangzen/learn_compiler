# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/TargetInfo/CMakeLists.txt

Source group: `group-006464-c62c69fb5bc9`
Grouped report: `Docs/researches/groups/group-006464-c62c69fb5bc9_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/TargetInfo/CMakeLists.txt`
Purpose: Build definition for the AMDGPU target-info component library.

Important symbols/configuration:
- Creates `LLVMAMDGPUInfo` from `AMDGPUTargetInfo.cpp`.
- Links against LLVM `MC` and `Support`.
- Adds the library to the `AMDGPU` component.

Dependencies:
- CMake/LLVM build system macros, especially `add_llvm_component_library`.

Integration role:
- Separates lightweight target-info registration into its own component, consistent with LLVM’s modular target build layout.

Risks:
- If source or link dependencies drift, target initialization can fail at build or link time even though backend code exists.
- The component boundary matters for consumers that link only target-info vs full backend.

Study notes:
- Confirms `TargetInfo` is intentionally tiny and independently linkable.
