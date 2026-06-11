# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/TargetInfo/AMDGPUTargetInfo.cpp

Source group: `group-006464-c62c69fb5bc9`
Grouped report: `Docs/researches/groups/group-006464-c62c69fb5bc9_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/TargetInfo/AMDGPUTargetInfo.cpp`
Purpose: Registers the AMDGPU target triples with LLVM’s `TargetRegistry`.

Important symbols/configuration:
- `getTheR600Target()` and `getTheGCNTarget()` each return a process-wide static `Target`.
- `LLVMInitializeAMDGPUTargetInfo()` registers:
  - `Triple::r600` as `"r600"` / `"AMD GPUs HD2XXX-HD6XXX"`
  - `Triple::amdgcn` as `"amdgcn"` / `"AMD GCN GPUs"`
- Uses `LLVM_ABI` and `LLVM_EXTERNAL_VISIBILITY` so the initializer is exported for LLVM’s target initialization flow.

Dependencies:
- `TargetInfo/AMDGPUTargetInfo.h` for declarations.
- `llvm/MC/TargetRegistry.h` for `RegisterTarget`.
- `llvm/Support/Compiler.h` for visibility/ABI macros.

Integration role:
- Entry point for making AMDGPU target info discoverable to the rest of LLVM, especially CLI tools and libraries that initialize targets dynamically.

Risks:
- Very small file, but correctness depends on stable target names/triples; changing strings affects command-line target selection and downstream tooling expectations.
- `Target` objects are function-local statics, so lifecycle/identity assumptions rely on standard static initialization semantics.

Study notes:
- This is infrastructure glue, not codegen logic.
- Useful as the minimal map from LLVM triples to AMDGPU backend target objects.
