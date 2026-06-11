# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUPromoteKernelArguments.cpp

Source group: `group-006440-3b9dd55ae405`
Grouped report: `Docs/researches/groups/group-006440-3b9dd55ae405_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUPromoteKernelArguments.cpp`
- Purpose: function pass that recursively upgrades kernel pointer arguments and derived loaded pointers from flat/generic to global address space when memory-clobber analysis says the loaded pointer remains unmodified before use.
- Main state: `MemorySSA *MSSA`, `AliasAnalysis *AA`, `Instruction *ArgCastInsertPt`, and worklist `Ptrs`. `run` seeds the worklist with kernel arguments in flat/global/constant AS and iteratively calls `promotePointer`.
- Traversal logic: `enqueueUsers` walks uses through `load`, `gep`, `addrspacecast`, and `bitcast`. For loads whose pointer operand still strips back to the tracked base and is not clobbered (`AMDGPU::isClobberedInFunction`), it queues the load result for recursive promotion.
- Promotion behavior: `promoteLoad` only tags simple loads with `"amdgpu.noclobber"` metadata. `promotePointer` inserts `addrspacecast` flat->global and then global->flat, replacing original uses with the cast-back except inside the cast itself; later inference passes are expected to fold/rewrite the address space more aggressively.
- Integration role: this is kernel-entry-only IR preparation for later AMDGPU address-space inference and optimization. It preserves all analyses except CFG/MemorySSA nuances in the new PM wrapper.
- Risks/limits: only simple loads are tagged/promoted, recursion only follows a narrow use set, and the transformation relies on later `InferAddressSpaces`-style cleanup rather than directly rewriting all consumers. Incorrect clobber reasoning would be high impact, so the pass stays conservative.
- Study notes: the essential pattern is “mark non-clobbered loaded pointers, wrap flat pointers in global/flat casts, then let later passes canonicalize.” `getInsertPt` matters because casts are inserted after static allocas but before dynamic ones.
