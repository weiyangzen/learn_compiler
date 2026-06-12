# Research: sources/llvm-project/flang/include/flang/Optimizer/OpenMP/Support/RegisterOpenMPExtensions.h

## Purpose
`RegisterOpenMPExtensions.h` declares hooks for registering FIR-specific OpenMP extensions with an MLIR dialect registry.

## Important APIs/data structures
APIs are `registerOpenMPExtensions`, `registerAttrsExtensions`, `registerTransformationalAttrsDependentDialects`, and `registerOpInterfacesExtensions`, all in namespace `fir::omp` and all taking `mlir::DialectRegistry &`.

## Control flow
Initialization code calls the top-level registration function or selected sub-functions to attach attribute models, dependent dialects, and operation interface models before OpenMP transformations run.

## Dependencies
The header forward-declares `mlir::DialectRegistry` and otherwise avoids heavy includes.

## Integration points
`InitFIR.h` calls `fir::omp::registerOpenMPExtensions` from `addFIRExtensions`. OpenMP transformations that inspect FIR attributes or operation interfaces rely on this registration path.

## Risks
Missing registration prevents external models from participating in interface dispatch, which can break transformations involving FIR operations and OpenMP attributes.

## Test/build signals
Successful build validates declarations. Runtime initialization tests should confirm FIR contexts register OpenMP extensions and that OpenMP transformations see FIR operation/attribute models.
