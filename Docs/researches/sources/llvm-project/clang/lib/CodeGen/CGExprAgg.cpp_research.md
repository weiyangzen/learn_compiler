# Research: sources/llvm-project/clang/lib/CodeGen/CGExprAgg.cpp

Source group: `group-004878-08af248e3737`
Grouped report: `Docs/researches/groups/group-004878-08af248e3737_research.md`

## `sources/llvm-project/clang/lib/CodeGen/CGExprAgg.cpp`

- Purpose: aggregate-expression codegen for Clang `CodeGenFunction`. `AggExprEmitter` lowers AST nodes whose evaluation kind is aggregate into LLVM memory operations, constructor/destructor calls, array/record initialization loops, atomic aggregate loads/stores, and aggregate copies.
- Important symbols:
  - `AggExprEmitter`: `StmtVisitor` that drives all aggregate lowering.
  - `EnsureSlot` / `EnsureDest`: materialize destination storage when the aggregate result cannot be ignored.
  - `withReturnValueSlot`: central helper for calls returning aggregates; decides whether to use the final destination or a temporary based on aliasing, GC barriers, destruction, and sret address-space mismatch.
  - `EmitFinalDestCopy` / `EmitCopy`: unify copy-out semantics, including non-trivial C struct copy/move hooks and GC-aware memmove.
  - `EmitArrayInit`: emits explicit element init plus filler/zero-init loop, with EH cleanup for partially-constructed arrays.
  - `CheckAggExprForMemSetUse` / `GetNumNonZeroBytesInInit`: memset heuristic for large mostly-zero aggregates.
  - `DoZeroInitPadding`: zeroes record padding/bitfield storage when `shouldZeroInitPadding()` is enabled.
- Configuration and target-sensitive behavior:
  - Honors GC mode via `TypeRequiresGCollection` / `needsGC`.
  - Uses target ABI hooks for sret address space, base/field overlap, CUDA surface/texture copies, HLSL constant-buffer copies, and ObjC GC collectable memmove.
  - Handles `StrictVTablePointers`-adjacent object layout concerns indirectly through overlap/tail-padding logic and explicit no-overlap vs may-overlap flags.
  - Sensitive to language options: C vs C++, HLSL, coroutines, atomics, volatile, `[[no_unique_address]]`, non-trivial C structs, and zero-init-padding codegen options.
- Dependencies and integration role:
  - Heavily orchestrates `CodeGenFunction`, `CodeGenModule`, `ConstantEmitter`, `CGRecordLayout`, `CGCXXABI`, ObjC runtime, HLSL runtime, EH cleanup stack, and LLVM IR builder APIs.
  - Serves as the aggregate counterpart to scalar/complex/C++ expression emitters by implementing `CodeGenFunction::EmitAggExpr`, `EmitAggExprToLValue`, `EmitAggFinalDestCopy`, and `EmitAggregateCopy`.
  - Bridges AST semantics to ABI-safe memory IR: constructors, copy/move semantics, array cookies/cleanups, padding initialization, and memcpy/memmove selection.
- Risks / tricky areas:
  - Lifetime correctness is subtle around `withReturnValueSlot`, temporaries, destructor scheduling, and eager lifetime-end emission.
  - Overlap handling is critical: `getOverlapForFieldInit` / `getOverlapForBaseInit` avoid corrupting reused tail padding in `[[no_unique_address]]` and base-subobject layouts.
  - Array init has complex exception-safety paths using irregular partial-array cleanups and `endOfInit` tracking.
  - Cast handling includes special cases for padded atomics, union casts, address spaces, and HLSL flattening; these are easy places for ABI regressions.
  - Memset optimization is heuristic and must stay aligned with zero-initializability rules and side-effecting initializers.
- Study notes:
  - Read `EmitAggExpr` -> `AggExprEmitter::Visit*` -> `EmitFinalDestCopy` as the main control flow.
  - For initialization semantics, focus on `VisitCXXParenListOrInitListExpr`, `EmitArrayInit`, `EmitInitializationToLValue`, and `EmitNullInitializationToLValue`.
  - For ABI-sensitive copying, compare `EmitCopy` and `CodeGenFunction::EmitAggregateCopy`.
  - HLSL support is not incidental; this file contains dedicated flatten-and-cast logic for aggregate/vector splats and elementwise conversions.
