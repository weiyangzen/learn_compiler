# Research: sources/llvm-project/llvm/include/llvm/IR/IntrinsicsSPIRV.td

Source group: `group-006212-abe69b139d5b`
Grouped report: `Docs/researches/groups/group-006212-abe69b139d5b_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/IntrinsicsSPIRV.td`
- Purpose: SPIR-V-specific LLVM intrinsic catalog under `llvm.spv.*`, covering type/name/decoration assignment, pointer/type manipulation, control-flow constructs, memory/resource operations, subgroup/wave ops, shader math helpers, and resource-handle APIs.
- Important symbols/configuration: defines `generic_ptr_ty : LLVMQualPointerType<4>` for generic-storage-class casting; mixes low-level IR-construction intrinsics (`assign_type`, `assign_ptr_type`, `gep`, `switch`, `loop_merge`) with higher-level shader/resource builtins (`resource_sample*`, `resource_getdimensions*`, subgroup ops, barriers).
- Dependencies: uses core intrinsic machinery plus many polymorphic helpers (`LLVMMatchType`, `LLVMScalarOrSameVectorWidth`, `LLVMVectorElementType`); several entries are bound to Clang builtins such as subgroup queries and group barrier builtins.
- Integration role: acts as the SPIR-V backend/frontend bridge for concepts that do not map cleanly onto generic LLVM IR, especially SPIR-V decorations, storage classes, resource handles, subgroup semantics, and image/sampler operations.
- Risks: many intrinsics are semantically rich but only weakly typed via `llvm_any_ty`/`llvm_vararg_ty`, so misuse can slip through until later translation stages. Memory and convergence attributes are critical here: barriers, subgroup ops, masked gather/scatter, and resource counter updates depend on exact flags for legality and optimization safety.
- Study notes: the file naturally splits into four strata: SPIR-V metadata/control-flow construction intrinsics, generic math/subgroup helpers, resource/image/pointer APIs, and storage-class/decorations utilities. The broad use of polymorphic `any` types signals that much semantic checking is deferred to SPIR-V translation/lowering logic rather than TableGen alone.
