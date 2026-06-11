# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUTargetMachine.h

Source group: `group-006444-8937f18c1b81`
Grouped report: `Docs/researches/groups/group-006444-8937f18c1b81_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUTargetMachine.h`
- **Purpose:** Declares the AMDGPU target-machine hierarchy plus legacy pass-config entry points.
- **Important symbols/configuration:** `AMDGPUTargetMachine` exposes object-file lowering, pass-builder callback registration, alias-analysis registration, address-space semantics, module splitting, and machine scheduler creation. `GCNTargetMachine` adds GCN subtarget caching, TTI, pipeline building, MIR YAML hooks, and post-machine scheduling. `AMDGPUPassConfig` provides shared legacy-PM helpers.
- **Dependencies:** Depends on `GCNSubtarget`, `CodeGenTargetMachineImpl`, `TargetPassConfig`, and MIR/YAML interfaces from LLVM codegen.
- **Integration role:** This header is the public interface consumed by the rest of the AMDGPU backend; the `.cpp` supplies all behavioral policy.
- **Risks:** Static booleans (`EnableFunctionCalls`, `EnableObjectLinking`, `EnableLowerModuleLDS`) are global mutable backend state rather than per-instance config, so reasoning about cross-compilation contexts requires care.
- **Study notes:** Useful map for locating virtual hooks implemented in the `.cpp`: scheduler selection, TTI, codegen pipeline, MIR serialization, and address-space policy.
