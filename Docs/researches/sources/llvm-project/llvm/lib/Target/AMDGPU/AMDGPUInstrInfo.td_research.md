# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUInstrInfo.td

Source group: `group-006435-12be25d07fe5`
Grouped report: `Docs/researches/groups/group-006435-12be25d07fe5_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUInstrInfo.td`
- Purpose: TableGen source defining AMDGPU SelectionDAG node type profiles, custom DAG nodes, and PatFrags that bridge LLVM intrinsics to AMDGPUISD/custom nodes.
- Important symbols/configuration:
  - Type profiles such as `AMDGPUDTIntTernaryOp`, `AMDGPUFPClassOp`, `AMDGPUFPPackOp`, `AMDGPUDivScaleOp`, `AMDGPUFmasOp` constrain operand/result typing for custom nodes.
  - Control-flow/call nodes: `AMDGPUif`, `AMDGPUelse`, `AMDGPUloop`, `AMDGPUcall`, `AMDGPUtc_return*`, `AMDGPUtrap`, `AMDGPUendpgm`, `AMDGPUreturn_to_epilog`, etc.
  - Math/bit-manipulation/custom hardware nodes: `AMDGPUrcp_impl`, `AMDGPUlog_impl`, `AMDGPUrsq_impl`, `AMDGPUpkrtz_f16_f32_impl`, `AMDGPUbfe_*`, `AMDGPUfmed3_impl`, `AMDGPUperm_impl`, and many others.
  - Memory/register nodes: `AMDGPUregister_load/store`, `AMDGPUstore_mskor`, `AMDGPUatomic_cmp_swap`, `AMDGPUflat/global_load_monitor`.
  - `PatFrags` map intrinsics and custom DAG nodes together, e.g. `AMDGPUrcp`, `AMDGPUfmed3`, `AMDGPUbfe_i32`, `AMDGPUpkrtz_f16_f32`, `AMDGPUdiv_fmas`.
- Dependencies/configuration:
  - Uses standard TableGen constructs (`SDNode`, `SDTypeProfile`, `PatFrags`, `SDNP*` flags).
  - Encodes side effects, chains, glue behavior, commutativity/associativity, and memory semantics used later by ISel and DAG combines.
- Integration role: foundational backend declarative layer. The `.td` definitions determine how AMDGPU-specific operations appear in SelectionDAG and how LLVM intrinsics/custom ops share matching infrastructure.
- Risks:
  - Incorrect `SDTypeProfile` or `SDNP*` flags can silently mis-model memory, control, or glue behavior, causing selection or scheduling bugs.
  - PatFrag reuse couples intrinsic lowering and custom-node matching; changing one alias can affect multiple combine/select paths.
- Study notes:
  - This file is a map of backend vocabulary more than executable logic. The recurring `*_impl` nodes represent hardware-oriented operations, while PatFrags expose them through intrinsics and generic DAG patterns.
  - The comments around special semantics, like legacy FP behavior or `mulhi24` non-associativity, are important because they justify why some nodes are not marked associative/commutative.
