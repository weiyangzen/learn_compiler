# Research: sources/llvm-project/llvm/include/llvm/Frontend/Atomic/Atomic.h

Source group: `group-006194-7cf431fff6dc`
Grouped report: `Docs/researches/groups/group-006194-7cf431fff6dc_research.md`

## `sources/llvm-project/llvm/include/llvm/Frontend/Atomic/Atomic.h`
- Purpose: shared frontend/codegen helper abstraction for emitting atomic operations, including direct IR atomics and libcalls.
- Core abstraction: `AtomicInfo` stores builder, atomic/value type sizes, alignments, libcall policy, and an alloca insertion point. Derived classes must provide pointer access, TBAA decoration, and `CreateAlloca`.
- Important APIs: `shouldCastToInt`, `EmitAtomicLoadOp`, `EmitAtomicLibcall`, `EmitAtomicCompareExchangeLibcall`, `EmitAtomicCompareExchangeOp`, `EmitAtomicCompareExchange`, `EmitAtomicLoadLibcall`, `EmitAtomicStoreLibcall`.
- Configuration knobs: `UseLibcall`, `AtomicSizeInBits` vs `ValueSizeInBits`, `AtomicAlign` vs `ValueAlign`, and `hasPadding()` all guide whether the frontend can use direct IR operations or needs helper calls/casts.
- Dependencies: `IRBuilder`, `Module`, IR types/instructions/constants, `Align`.
- Integration role: this is a reusable frontend-facing layer for language frontends that need LLVM IR generation for C/C++-style atomic semantics.
- Risks/study notes: the header exposes the abstraction boundary but not policy details; `getAtomicSizeValue` hardcodes `size_t` as 64-bit in this shared layer, with a TODO noting target-specific future work.
