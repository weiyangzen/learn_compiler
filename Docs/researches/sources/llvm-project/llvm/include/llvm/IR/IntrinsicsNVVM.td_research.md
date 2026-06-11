# Research: sources/llvm-project/llvm/include/llvm/IR/IntrinsicsNVVM.td

Source group: `group-006211-ecfa7bd67327`
Grouped report: `Docs/researches/groups/group-006211-ecfa7bd67327_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/IntrinsicsNVVM.td`

This TableGen file is the canonical source for LLVM’s NVVM/NVPTX intrinsic surface. It defines NVVM-specific intrinsic names, signatures, attributes, Clang builtin exposure, and large generated families for PTX features ranging from scalar math to WMMA/MMA/TMA/tcgen05. The opening comments matter: they establish a design rule that simple PTX instructions should map 1:1 to intrinsics, while high-variant instruction families should collapse variability into trailing immediate “flags” arguments annotated with `ImmArg`.

Important symbols and configuration:
- Address-space pointer aliases such as `llvm_global_ptr_ty`, `llvm_shared_ptr_ty`, `llvm_tmem_ptr_ty`, and `llvm_shared_cluster_ptr_ty` encode PTX memory spaces directly into intrinsic signatures.
- Global constants like `WARP_SIZE`, `MAX_GRID_SIZE_*`, and `MAX_BLOCK_SIZE_*` feed `Range<...>` constraints for special-register intrinsics.
- `WMMA_REGS` is the central type-shape table for tensor-core fragments. Its large `!cond` maps `(geometry, fragment, PTX element type, sparsity)` to exact LLVM register tuples; this is the ABI-critical part for WMMA/MMA/ldmatrix/stmatrix lowering.
- Name builders such as `WMMA_NAME_LDST`, `WMMA_NAME`, `MMA_NAME`, `MMA_SP_NAME`, `LDMATRIX_NAME`, `STMATRIX_NAME`, and `IntrinsicName` generate stable record names and sometimes explicit IR names when default LLVM naming would be wrong.
- Enumerator classes like `MMA_OPS`, `MMA_LDST_OPS`, `LDMATRIX_OPS`, `STMATRIX_OPS`, and `NVVM_MMA_OPS` define the allowed geometry/type product spaces; support filters like `NVVM_WMMA_SUPPORTED`, `NVVM_MMA_SUPPORTED`, `NVVM_MMA_SP_SUPPORTED`, `NVVM_LDMATRIX_SUPPORTED`, and tcgen/TMA block-scale predicates prune invalid combinations.
- Utility wrappers `NVVMBuiltin`, `NVVMPureIntrinsic`, `DefaultAttrsIntrinsicFlags`, `PTXReadSRegIntrinsic*`, and `PTXAtomicWithScope*` standardize builtin exposure and attribute sets.

Dependencies visible in the file:
- LLVM TableGen intrinsic infrastructure: `Intrinsic`, `DefaultAttrsIntrinsic`, `LLVMType`, `LLVMQualPointerType`, `IntrinsicProperty`, `ArgIndex`, `RetIndex`, `Range`, `ImmArg`, `ArgInfo`, `ClangBuiltin`, and polymorphic matcher types like `LLVMMatchType<0>`.
- PTX/NVVM ISA semantics are encoded directly in names, range checks, address spaces, and fragment layouts; this file assumes backend support will interpret enums/flags consistently.

Integration role:
- This file is not implementation logic itself; it is the schema that generates LLVM intrinsic records consumed by IR parsing, verifier expectations, Clang builtin mapping, and NVPTX backend lowering.
- It bridges frontend spellings (`NVVMBuiltin`) and backend pattern matching by fixing intrinsic names, operand order, memory effects, convergence, and immediate constraints.
- The most consequential generated families are WMMA/MMA/MMA.SP, `ldmatrix`/`stmatrix`, async copy/TMA, `mbarrier`, fence/barrier ops, texture/surface ops, special-register reads, and `tcgen05` tensor-memory instructions.

Risks and maintenance hazards:
- `WMMA_REGS` and the support-predicate classes are dense manual truth tables. Any PTX ISA expansion can require synchronized edits across fragment typing, name generation, and validity filters; a mismatch here would silently produce wrong IR signatures or expose unsupported variants.
- Immediate-flag design is deliberate but brittle: enum encodings and backend interpretation must stay aligned, especially in block-scale, sparse MMA, tensormap replacement, and tcgen05 families.
- Attribute correctness is security/performance relevant. Many intrinsics depend on exact `IntrConvergent`, memory-effect, `ReadOnly`/`WriteOnly`, `NoCapture`, `Range`, and `ImmArg` annotations for legality and optimization safety.
- Address-space distinctions are pervasive. Using the wrong pointer type changes semantics for shared/global/cluster/tensor memory and would break lowering or alias assumptions.
- Non-sync vs sync shuffle/vote/barrier modeling is subtle; the comments explicitly justify inaccessible-memory effects to prevent unsafe reordering.

Study notes:
- Read this file in layers: utility/type aliases first, then `WMMA_REGS`, then operation enumerators/predicates, then the generated `def` loops.
- For tensor-core work, the critical path is `WMMA_REGS` -> `NVVM_MMA_OPS` -> `*_SUPPORTED` predicates -> `NVVM_MMA`/`NVVM_MMA_SP`/`NVVM_LDMATRIX`/`NVVM_STMATRIX`.
- For memory-movement features, focus on `cp_async*`, `mbarrier*`, TMA `cp_async_bulk_tensor_*`, and `tcgen05_*`; those sections encode both operand ABI and immediate-flag contracts.
- The auto-upgrade comment block near the top is also useful context: several old NVVM intrinsics are intentionally removed in favor of generic LLVM intrinsics or IR constructs.
