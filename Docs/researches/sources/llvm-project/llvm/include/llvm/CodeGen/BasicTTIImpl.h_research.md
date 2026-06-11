# Research: sources/llvm-project/llvm/include/llvm/CodeGen/BasicTTIImpl.h

Source group: `group-006169-446f08bd21a9`
Grouped report: `Docs/researches/groups/group-006169-446f08bd21a9_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/BasicTTIImpl.h`
- Purpose: CRTP base for target `TargetTransformInfo` implementations built on target-independent CodeGen plus `TargetLowering`/`TargetSubtargetInfo`. It supplies broad default cost modeling and legality answers so backends only override target-specific behavior.
- Important symbols: `BasicTTIImplBase<T>`, `BasicTTIImpl`, helper cost routines for shuffles, scalarization, masked memory, legalization, reductions, intrinsics, casts, interleaved memory, and loop unrolling. `getST()` and `getTLI()` are required hooks in the derived type.
- Dependencies: heavy on LLVM IR, TTI, `TargetLowering`, `TargetMachine`, `TargetSubtargetInfo`, vector type utilities, `RTLIB`, and loop/analysis APIs. Many methods delegate to `getTLI()` or recursively to `thisT()` for target overrides.
- Integration role: this is the common “fallback TTI” layer used by backends to answer optimizer questions about legality, profitability, instruction cost, memory cost, vectorization, reductions, intrinsics, cache/prefetch behavior, and loop transforms.
- Risks: much of the model is heuristic and intentionally rough. Many paths assume scalarization when unsupported, frequently return `InstructionCost::getInvalid()` for scalable vectors, and encode fixed constants like call cost `10`, register width `32`, split cost `1`, FP arithmetic multiplier `2`, etc. Those defaults are safe as generic estimates but can materially mislead optimization if a backend does not override them.
- Study notes: key patterns are “legal/promote/custom/expand” branching via `TargetLowering`, recursive scalar fallback, and shuffle classification via masks (`improveShuffleKindFromMask`). The intrinsic cost logic is especially central: it maps many LLVM intrinsics to ISD ops, expansion recipes, or libcall approximations.
