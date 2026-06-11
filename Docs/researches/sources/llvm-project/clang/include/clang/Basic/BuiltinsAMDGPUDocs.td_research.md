# Research: sources/llvm-project/clang/include/clang/Basic/BuiltinsAMDGPUDocs.td

Source group: `group-004783-7fe2fd2152de`
Grouped report: `Docs/researches/groups/group-004783-7fe2fd2152de_research.md`

## `sources/llvm-project/clang/include/clang/Basic/BuiltinsAMDGPUDocs.td`
- Purpose: documentation companion for AMDGPU builtins. It supplies structured documentation records consumed by `clang-tblgen -gen-builtin-docs` to generate `AMDGPUBuiltinReference.rst`.
- Important symbols/configuration: `GlobalDocumentation` provides the generated document preamble and explicitly names cross-reference sources; `DocumentationCategory` records group builtins; `Documentation` records attach prose to builtin defs from `BuiltinsAMDGPU.td`.
- Covered areas: ABI register access docs, WMMA docs split by GFX11/GFX12/GFX1250 behavior, and a wave data exchange doc for `__builtin_amdgcn_wave_shuffle`. Several WMMA docs capture operand replication, signedness/clamp flags, reuse hints, and scale/exponent semantics.
- Dependencies: relies on the base documentation model from [`BuiltinsBase.td`](sources/llvm-project/clang/include/clang/Basic/BuiltinsBase.td); is included directly by [`BuiltinsAMDGPU.td`](sources/llvm-project/clang/include/clang/Basic/BuiltinsAMDGPU.td).
- Integration role: keeps user-facing builtin semantics near the declarative definitions without mixing prose into codegen/sema sources. `Documentation` references in the AMDGPU builtin file are the join point.
- Risks: documentation coverage is intentionally incomplete; the intro warns that some descriptions were AI-assisted and that the API is unstable across LLVM releases. Drift between doc text and prototype/feature definitions is possible because many builtins still have no explicit doc record.
- Study notes: useful for understanding intended semantics of WMMA variants and the meaning of `ArgNames`, but not authoritative for enforcement details; the intro itself points to Sema and CodeGen files as the next place to study when behavior matters.
