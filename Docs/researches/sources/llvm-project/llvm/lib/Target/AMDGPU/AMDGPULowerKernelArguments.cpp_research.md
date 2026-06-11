# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPULowerKernelArguments.cpp

Source group: `group-006438-ba897a616267`
Grouped report: `Docs/researches/groups/group-006438-ba897a616267_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPULowerKernelArguments.cpp`
- Purpose: function pass that rewrites `AMDGPU_KERNEL` IR arguments into explicit loads from `amdgcn_kernarg_segment_ptr`, using subtarget-provided kernarg base/size/offset info; it also skips `inreg` args, rewrites `byref` args to pointer GEPs, widens sub-dword scalars for shift/extract lowering, and preserves v3 vector load shape via a v4 load plus shuffle.
- Key symbols/deps/integration: `lowerKernelArguments`, `addAliasScopeMetadata`, `getInsertPt`; depends on `GCNSubtarget`, `TargetPassConfig`, `DominatorTree`, `DataLayout`, capture/alias analyses, and emits metadata such as `!invariant.load`, `!range`, `!nonnull`, `!dereferenceable`, `!alias.scope`, `!noalias`. Risks/study notes: alignment is called out as partially broken with explicit arg offsets, local/region pointer args are skipped on targets without usable DS offsets, and the pass mutates argument uses aggressively, so downstream assumptions about original IR arguments no longer hold.
