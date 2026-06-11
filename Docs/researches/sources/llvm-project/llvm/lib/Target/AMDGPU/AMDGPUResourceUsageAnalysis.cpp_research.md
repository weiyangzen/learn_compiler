# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUResourceUsageAnalysis.cpp

Source group: `group-006443-fab085a3de21`
Grouped report: `Docs/researches/groups/group-006443-fab085a3de21_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUResourceUsageAnalysis.cpp`
- Purpose: computes per-`MachineFunction` AMDGPU resource usage metadata: VGPR/AGPR/SGPR counts, VCC/flat scratch usage, private/callee segment sizes, named barriers, recursion/indirect-call flags, and direct callee list.
- Key entry points: legacy `AMDGPUResourceUsageAnalysisWrapperPass::runOnMachineFunction`, new-PM `AMDGPUResourceUsageAnalysis::run`, and core `AMDGPUResourceUsageAnalysisImpl::analyzeResourceUsage`.
- Important configuration: hidden cl options `amdgpu-assume-external-call-stack-size` and `amdgpu-assume-dynamic-stack-object-size`; both default to conservative nonzero values, but are forced to `0` for code object v5+ / `AMDPAL` unless explicitly overridden.
- Register/resource logic: `UsesFlatScratch` is derived from `FLAT_SCR_*` liveness plus preloaded flat scratch init, then suppressed when all uses are implicit flat-instruction uses; `NumExplicitSGPR`/`NumAGPR`/`NumVGPR` come from `SIRegisterInfo`, with manual VGPR max scan when calls exist.
- Call handling: tracks known callees through a callee operand lookup, marks recursion when callee is absent or may recurse, treats declarations/unknown callees as indirect, and in non-object-linking mode pessimistically inflates callee scratch and enables VCC/flat scratch/dynamic-stack assumptions.
- Dependencies: `SIMachineFunctionInfo`, `GCNSubtarget`, `SIInstrInfo`, `SIRegisterInfo`, `MachineFrameInfo`, `MachineRegisterInfo`, target/code-object utilities from AMDGPU headers.
- Integration role: feeds later metadata emission and occupancy/resource decisions; comments explicitly tie results to hardware register programming.
- Risks: manual VGPR scan ignores call/meta instructions by design and assumes unreachable special registers never appear; indirect-call/resource assumptions can materially change emitted metadata; object-linking mode intentionally shifts responsibility to the linker.
- Study notes: the most AMDGPU-specific behavior is around flat scratch suppression and callgraph pessimism; compare with callers that consume `SIFunctionResourceInfo` to see how these booleans alter final kernel descriptors.
