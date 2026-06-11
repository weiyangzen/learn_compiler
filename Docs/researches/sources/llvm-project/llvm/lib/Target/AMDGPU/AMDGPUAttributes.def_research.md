# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUAttributes.def

Source group: `group-006430-4706f0cf7aa0`
Grouped report: `Docs/researches/groups/group-006430-4706f0cf7aa0_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUAttributes.def`
- Purpose: X-macro list of AMDGPU function attributes that mean “this implicit kernel input is not needed”.
- Important symbols/config: entries like `amdgpu-no-dispatch-ptr`, `amdgpu-no-queue-ptr`, `amdgpu-no-workitem-id-y`, `amdgpu-no-flat-scratch-init`, `amdgpu-no-wwm`.
- Dependencies: intended for repeated inclusion; consumers define `AMDGPU_ATTRIBUTE` to generate enums, masks, and string tables.
- Integration role: canonical source for implicit-input attribute naming, especially in `AMDGPUAttributor.cpp`.
- Risks: ordering is semantic because consumers build bit positions from inclusion order; adding/removing entries changes masks and enums everywhere this file is expanded.
- Study notes: read alongside the attributor enums/macros to see how one list drives positions, bitmasks, and manifest strings.
