# Research: sources/llvm-project/llvm/include/llvm/Frontend/OpenMP/OMPKinds.def

Source group: `group-006197-d14106ea24d3`
Grouped report: `Docs/researches/groups/group-006197-d14106ea24d3_research.md`

## `sources/llvm-project/llvm/include/llvm/Frontend/OpenMP/OMPKinds.def`
- Purpose: X-macro registry for OpenMP frontend/runtime metadata. It centralizes runtime type aliases, array/struct/function type shapes, ICV metadata, runtime entrypoints, IR attribute presets, ident flags, cancel/default/proc-bind enums, context traits, requires traits, and assume-clause descriptors.
- Important symbols/configuration: macro families such as `OMP_TYPE`, `OMP_STRUCT_TYPE`, `OMP_FUNCTION_TYPE`, `OMP_RTL`, `OMP_RTL_ATTRS`, `OMP_IDENT_FLAG`, `OMP_TRAIT_*`, and `OMP_ASSUME_CLAUSE`. The file is explicitly “under transition to `OMP.td`”, so directive/clause enumeration has already moved out.
- Dependencies: assumes surrounding includer provides `Ctx`, `M`, `DefaultTargetAS`, `OptimisticAttributes`, LLVM IR type builders, `AttributeSet`, `MemoryEffects`, `CaptureInfo`, etc. This file is not standalone C++; it is meant to be re-included under different macro definitions.
- Integration role: drives consistent enum/type/function-table generation across OpenMP codegen and runtime-call lowering. The `OMP_RTL`/`OMP_RTL_ATTRS` blocks are especially ABI-relevant because they define signatures and optimizer-visible attributes for OpenMP and target offload runtime calls.
- Risks: macro misuse or include-context drift can silently generate inconsistent declarations; duplicated data exists conceptually with runtime headers (`ident_t` flags note this explicitly); long runtime lists are easy to desynchronize from actual runtime ABI; some attribute sets are conditionally optimistic and can affect optimization behavior.
- Study notes: read by logical block, not top-to-bottom as a normal header. The runtime section splits into signature declaration (`OMP_RTL`) and attribute declaration (`OMP_RTL_ATTRS`), and the trait sections encode OpenMP context selector/property spaces in a form suitable for enum/string-table generation.
