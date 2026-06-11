# Research: sources/llvm-project/clang/test/OpenMP/declare_target_nohost_variant_messages.cpp

Source group: `group-005848-8e1c4e85fa6e`
Grouped report: `Docs/researches/groups/group-005848-8e1c4e85fa6e_research.md`

## `sources/llvm-project/clang/test/OpenMP/declare_target_nohost_variant_messages.cpp`
- Purpose: validates interaction between `declare target ... device_type(nohost)` and `declare variant(... match(device={kind(host)}))`.
- Important symbols/config: `fun/fun1/fun2` as nohost bases, `host_function/host_function2/not_a_host_function` as host-side variants; OpenMP 5.2 only with registered AMDGPU target.
- Dependencies/integration: sema must reject host variant binding when the selected declaration is still marked unavailable on host, but allow it when the variant itself lives in a host declare-target region.
- Risks/study notes: subtle distinction between “host match exists” and “host-callable implementation exists”; useful for availability propagation logic.
