# Research: sources/llvm-project/clang/test/OpenMP/declare_target_local_codegen.cpp

Source group: `group-005848-8e1c4e85fa6e`
Grouped report: `Docs/researches/groups/group-005848-8e1c4e85fa6e_research.md`

## `sources/llvm-project/clang/test/OpenMP/declare_target_local_codegen.cpp`
- Purpose: codegen coverage for OpenMP 6.0 `declare target local`, checking host/device LLVM IR for scalars, arrays, template statics, class statics, initialized globals, and `device_type(nohost)` fallback behavior.
- Important symbols/config: `local_scalar`, `local_array`, `local_nohost_var`, `LocalStorage<T>::value`, `PlainStruct::s_member`, `local_init_var`; `read_local_storage<T>()`; `use_local_vars`, `use_nohost_local_vars`, `use_new_local_vars`; host/device `RUN:` matrix uses `-fopenmp-version=60`, AMDGPU device IR, host bitcode handoff, and PCH reuse.
- Dependencies/integration: exercises `__tgt_target_kernel` host launch path, fallback outlined host functions, and device entry initialization via `__kmpc_target_init/__kmpc_target_deinit`; verifies device locals lower as direct globals/addressspace(1) accesses rather than mapped entries.
- Risks/study notes: `device_type(nohost)` with `local` is explicitly unsupported and only warned-then-treated-as-`any`; FileCheck is tightly line-coupled and will be brittle to IR shape changes, runtime ABI field reordering, or renamed kernel-argument layout.
