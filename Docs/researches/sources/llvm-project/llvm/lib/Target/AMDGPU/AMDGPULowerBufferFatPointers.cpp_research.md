# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPULowerBufferFatPointers.cpp

Source group: `group-006437-b75d5ce81609`
Grouped report: `Docs/researches/groups/group-006437-b75d5ce81609_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPULowerBufferFatPointers.cpp`

- Purpose: lowers AMDGPU buffer fat pointers (`addrspace(7)`) into forms the rest of the backend can handle: memory storage becomes integer-based, in-register manipulation becomes `{ptr addrspace(8), i32}` resource-plus-offset form, and actual memory ops become raw buffer intrinsics.
- Important symbols: `BufferFatPtrTypeLoweringBase`, `BufferFatPtrToIntTypeMap`, `BufferFatPtrToStructTypeMap`; `StoreFatPtrsAsIntsAndExpandMemcpyVisitor`; `LegalizeBufferContentTypesVisitor`; `FatPtrConstMaterializer`; `SplitPtrStructs`; pass wrapper `AMDGPULowerBufferFatPointers`.
- Dependencies: heavy use of LLVM IR rewriting infrastructure (`InstVisitor`, `ValueMapper`, `ValueMaterializer`, cloning, constant replacement, LowerMemIntrinsics), AMDGPU address-space constants/intrinsics, debug info handling, and target/subtarget info.
- Integration role: this is a major AMDGPU IR-lowering pass that runs before MIR/ISel constraints would reject 160-bit fat pointers. It rewrites interfaces, constants, memory operations, and pointer arithmetic while keeping semantics representable for later AMDGPU codegen.
- Risks: the pass deliberately creates transient invalid IR during type remapping and relies on later cleanup; many operations are explicitly unsupported and fatal (`memmove` on fat pointers, globals containing fat pointers, unsupported atomics/forms); alias precision degrades after lowering; correctness depends on keeping resource and offset parts synchronized through PHIs/selects/debug fragments.
- Study notes: the top-of-file comment is unusually accurate and should be treated as the execution plan. The actual orchestration in `run()` matches the documented phases closely: constant-expansion, memory marshalling rewrite, content legalization, type remap/function adaptation, then split-structure lowering.
