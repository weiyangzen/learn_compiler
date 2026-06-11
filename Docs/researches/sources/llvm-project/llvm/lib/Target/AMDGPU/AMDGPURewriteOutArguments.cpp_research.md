# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPURewriteOutArguments.cpp

Source group: `group-006443-fab085a3de21`
Grouped report: `Docs/researches/groups/group-006443-fab085a3de21_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPURewriteOutArguments.cpp`
- Purpose: IR `FunctionPass` that converts eligible pointer out-arguments into extra struct-return components, leaving behind an inlineable stub with the old ABI shape.
- Eligibility logic: `getStoredType` walks uses through bitcasts and requires only simple stores of a single consistent type, with a hard `MaxUses` cap of 10; `getOutArgumentType` further restricts to pointer args in alloca/private address space unless `amdgpu-any-address-space-out-arguments` is enabled, excludes `byval`/`sret`, and enforces a size budget.
- Key configuration: hidden opts `amdgpu-any-address-space-out-arguments` and `amdgpu-max-return-arg-num-regs` (default 16 registers worth of returns).
- Transformation flow: collects return instructions, uses `MemoryDependenceResults::getPointerDependencyFrom` at each exit to find the defining out-store, removes replaceable stores, creates `F.body` with new struct return type, moves the original body there, then rebuilds the original function as a stub that calls the body and stores extracted return elements back into old out-args.
- Attribute handling: copies function attributes, strips incompatible return attrs (`SExt`, `ZExt`, `NoAlias`) from the new struct-return body, and marks the old function `AlwaysInline`.
- Dependencies: LLVM IR building/manipulation, `MemoryDependenceAnalysis`, AMDGPU calling-convention helpers.
- Integration role: makes GPU-friendly multiple-register returns available to ordinary C-style APIs before later cleanup passes like `DeadArgumentElimination` and SROA/inlining.
- Risks: very conservative aliasing/usage model; only exact last-store-at-return patterns are accepted. Stub keeps poison values for now-unused pointer args and depends on later passes to erase dead ABI baggage.
- Study notes: the pass rewrites the callee shape, not the callers directly; the temporary compatibility stub is central to keeping the transform local.
