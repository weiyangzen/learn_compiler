# Research: sources/llvm-project/flang/include/flang/Optimizer/Transforms/MemoryUtils.h

## Purpose
`MemoryUtils.h` declares a reusable utility for replacing `fir.alloca` stack allocations with dynamically allocated storage and matching deallocation logic.

## Important APIs/data structures
Callback types are `MustRewriteCallBack`, `AllocaRewriterCallBack`, and `DeallocCallBack`. The main API is `fir::replaceAllocas(mlir::RewriterBase &, mlir::Operation *parentOp, MustRewriteCallBack, AllocaRewriterCallBack, DeallocCallBack)`.

## Control flow
Clients provide a predicate selecting allocas, a replacement allocator callback, and a deallocator callback. The utility finds deallocation points, asks the callback to produce replacement memory, inserts deallocation, and removes the original alloca if successful.

## Dependencies
It depends on FIR ops and MLIR rewriter forward declarations.

## Integration points
Memory allocation optimization and target-specific allocation lowering can use this utility to implement stack-to-heap or custom runtime allocation policies.

## Risks
The utility can fail when unregistered operations or OpenMP/OpenACC recipe operations make lifetime/deallocation analysis unsafe. Callback implementations must not erase the alloca themselves and must respect dominance of deallocation locations.

## Test/build signals
Tests should cover successful replacement, multiple deallocation locations, dominance-sensitive callbacks, refusal by allocator callback, OpenMP/OpenACC recipe failure cases, and unregistered operation handling.
