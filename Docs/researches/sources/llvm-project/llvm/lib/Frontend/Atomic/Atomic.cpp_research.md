# Research: sources/llvm-project/llvm/lib/Frontend/Atomic/Atomic.cpp

Source group: `group-006340-c737be609342`
Grouped report: `Docs/researches/groups/group-006340-c737be609342_research.md`

## `sources/llvm-project/llvm/lib/Frontend/Atomic/Atomic.cpp`
- Implements IR generation helpers for frontend-emitted atomic operations in `AtomicInfo`, covering direct LLVM atomic instructions and libcall fallbacks.
- `shouldCastToInt` decides when atomics must operate on integer bit patterns instead of the source type, especially for non-integer/non-pointer types and `cmpxchg` on FP values.
- Direct IR path includes `EmitAtomicLoadOp` and `EmitAtomicCompareExchangeOp`, which build `LoadInst` / `AtomicCmpXchgInst`, set ordering, volatility, weakness, alignment, and TBAA decoration.
- Libcall path includes generic `EmitAtomicLibcall`, plus specialized `EmitAtomicCompareExchangeLibcall`, `EmitAtomicLoadLibcall`, and `EmitAtomicStoreLibcall`; these materialize ABI-shaped calls like `__atomic_compare_exchange`, `__atomic_load`, and `__atomic_store`, with temporary allocas for by-pointer arguments/results.
- Dependencies are IR construction APIs (`IRBuilder`, `DerivedTypes`, `Module`, `DataLayout`) and target/ABI conversion helpers such as `toCABI`. Integration role is a frontend-side lowering shim before target-specific lowering.
- Risks/study notes: comments explicitly flag ABI gaps (`TODO` for `TargetLowering` / `TargetMachine` use, fixed `IntBits = 32`, “FIXME: types” for compare_exchange by-pointer args). Libcall ABI correctness is therefore sensitive to platform expectations.
