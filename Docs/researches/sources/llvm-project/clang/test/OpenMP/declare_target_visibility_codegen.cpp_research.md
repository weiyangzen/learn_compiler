# Research: sources/llvm-project/clang/test/OpenMP/declare_target_visibility_codegen.cpp

Source group: `group-005848-8e1c4e85fa6e`
Grouped report: `Docs/researches/groups/group-005848-8e1c4e85fa6e_research.md`

## `sources/llvm-project/clang/test/OpenMP/declare_target_visibility_codegen.cpp`
- Purpose: visibility-sensitive codegen for declare-target globals in OpenMP 4.5.
- Important symbols/config: static object `c`, static int `x`, hidden global `y`, default-visible `z`; checks only `z` gets an `.offloading.entry`, while internal/hidden symbols stay without offload entry emission.
- Dependencies/integration: host-side LLVM IR only, with offload target enabled.
- Risks/study notes: documents ABI rule that not every declare-target entity becomes an offload entry; linkage/visibility directly affect registration.
