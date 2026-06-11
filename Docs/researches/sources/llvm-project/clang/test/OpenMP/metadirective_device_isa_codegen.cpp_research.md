# Research: sources/llvm-project/clang/test/OpenMP/metadirective_device_isa_codegen.cpp

Source group: `group-005882-187eb2fa08b6`
Grouped report: `Docs/researches/groups/group-005882-187eb2fa08b6_research.md`

## `sources/llvm-project/clang/test/OpenMP/metadirective_device_isa_codegen.cpp`
- Purpose: host-side codegen test for `device={isa(...)}` context selection on `x86_64`.
- Important symbols/config: `x86_64_device_isa_selected` expects `parallel` lowering for `isa("sse2")`; `x86_64_device_isa_not_selected` expects fallback `single` lowering for unsupported ISA text.
- Dependencies/integration/risk: depends on target ISA knowledge embedded in Clang’s metadirective trait evaluation. Useful minimal test showing supported-ISA match changes runtime calls from `__kmpc_single` to `__kmpc_fork_call`.
