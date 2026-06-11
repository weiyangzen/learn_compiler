# Research: sources/llvm-project/clang/include/clang/Basic/BuiltinsAMDGPU.td

Source group: `group-004783-7fe2fd2152de`
Grouped report: `Docs/researches/groups/group-004783-7fe2fd2152de_research.md`

## `sources/llvm-project/clang/include/clang/Basic/BuiltinsAMDGPU.td`
- Purpose: primary TableGen database for Clang AMDGPU target builtins. It defines builtin spellings, prototypes, attributes, feature gates, optional documentation bindings, and some argument names for generated docs.
- Important symbols/configuration: `AMDGPUBuiltin` wraps `TargetBuiltin`, auto-adds `NoThrow`, sets `Spellings = [NAME]`, accepts a prototype string, attribute list, and `Features`. Feature strings such as `gfx1250-insts`, `wavefrontsize32`, `image-insts`, `wmma-256b-insts`, `fp8-insts`, and `gws` are the main availability mechanism.
- Visible builtin families: ABI/special-register accessors (`dispatch_ptr`, workgroup/workitem IDs, cluster IDs), instruction/memory ops (`s_*`, atomics, buffer/lds ops, fences), wave ops (ballot, shuffle, reductions), interpolation, deep-learning/MFMA/WMMA/SWMMAC/tensor ops, image/raytracing builtins, and legacy `__builtin_r600_*`.
- Dependencies: includes [`BuiltinsBase.td`](sources/llvm-project/clang/include/clang/Basic/BuiltinsBase.td) for builtin/attribute classes and [`BuiltinsAMDGPUDocs.td`](sources/llvm-project/clang/include/clang/Basic/BuiltinsAMDGPUDocs.td) for doc records. The doc file itself cites downstream consumers in Sema/CodeGen and LLVM intrinsic definitions.
- Integration role: this is declarative frontend metadata that later drives builtin recognition, semantic checks, feature gating, doc generation, and lowering selection. The prototype mini-language and attribute set are the ABI contract between this TableGen source and Clang builtin consumers.
- Risks: the file is large and duplication-heavy, so prototype drift, wrong feature tags, inconsistent wave-size gating, or missing `CustomTypeChecking` are easy failure modes. Comments already flag known fragility, e.g. `div_scale` address-space FIXME, deprecated ballot predecessors, and asyncmark GFX12 gap.
- Study notes: pay attention to recurring patterns rather than individual entries: `_Constant` parameters mean compile-time constraints; address spaces distinguish flat/global/LDS/private semantics; vector widths often encode hardware operand packing; later gfx generations add parallel builtin variants rather than replacing older ones.
