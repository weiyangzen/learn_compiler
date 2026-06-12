# Research: sources/llvm-project/flang/include/flang/Optimizer/Transforms/Utils.h

## Purpose
`Transforms/Utils.h` declares shared transform utilities for generating Minloc/Maxloc reduction loop nests.

## Important APIs/data structures
Callback aliases are `MinlocBodyOpGeneratorTy`, `InitValGeneratorTy`, and `AddrGeneratorTy`. The main API is `fir::genMinMaxlocReductionLoop`, which accepts a FIR builder, source array, callbacks, rank, element type, location, mask element type, result array, and a flag for logical scalar masks.

## Control flow
The utility generates a reduction loop nest around caller-provided initialization, address generation, and body-generation callbacks. The callbacks let intrinsic-specific lowering customize initialization, element address computation, and comparison/update logic.

## Dependencies
The header assumes FIR builder, MLIR values/types/locations, and LLVM function references/small vectors are visible through including contexts.

## Integration points
Lowering or simplification of `MINLOC` and `MAXLOC` intrinsics can use this helper to share loop generation while specializing comparison semantics and storage layout.

## Risks
Rank, mask handling, and callback contracts must align. Incorrect address callbacks or mask element typing can produce invalid loops or wrong reduction results.

## Test/build signals
Intrinsic lowering tests for `MINLOC` and `MAXLOC` with ranks, masks, and scalar logical masks should cover this utility indirectly.
