# Research: sources/llvm-project/clang/include/clang/Basic/BuiltinsSPIRVCommon.td

Source group: `group-004785-621e512bd5de`
Grouped report: `Docs/researches/groups/group-004785-621e512bd5de_research.md`

## `sources/llvm-project/clang/include/clang/Basic/BuiltinsSPIRVCommon.td`
This is the shared SPIR-V builtin set used across SPIR-V environments.

Important symbols/configuration:
- Includes `BuiltinsSPIRVBase.td`.
- Runtime/workgroup builtins:
  - `num_workgroups`, `workgroup_size`, `workgroup_id`
  - `local_invocation_id`, `global_invocation_id`
  - subgroup queries (`subgroup_size`, `num_subgroups`, `subgroup_id`, `subgroup_local_invocation_id`)
- Math/helper builtins:
  - `distance`, `length`, `smoothstep`
  - `subgroup_ballot`, `subgroup_shuffle`
  - `group_barrier`

Dependencies/integration role:
- Provides common SPIR-V frontend builtins independent of CL/Vulkan-specific extras.
- Uses generic prototypes like `void(...)` for polymorphic builtins, relying on `CustomTypeChecking` where necessary.

Risks:
- Variadic-plus-custom-checking builtins hide their true typing rules from the declaration site.
- `group_barrier` has no visible arguments, so any scope/memory semantics must be elsewhere.
- `subgroup_ballot` hardcodes `_ExtVector<4, uint32_t>` as the result shape, which is an ABI-relevant frontend choice.

Study notes:
- The visible split is “execution environment queries” vs “generic math/subgroup helpers.”
- For auditing, the custom-checking entries are the ones that need follow-up in sema/lowering code.
