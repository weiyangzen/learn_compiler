# Research: sources/llvm-project/flang/include/flang/Optimizer/OpenACC/Support/RegisterOpenACCExtensions.h

## Purpose
`RegisterOpenACCExtensions.h` declares registration hooks for FIR-specific OpenACC dialect extensions, attribute models, and dependent dialects.

## Important APIs/data structures
The exported APIs are `registerOpenACCExtensions`, `registerAttrsExtensions`, and `registerTransformationalAttrsDependentDialects`, all taking an `mlir::DialectRegistry &`.

## Control flow
Client setup code creates or receives an MLIR dialect registry and calls these functions to attach FIR-specific extension models to the registry before contexts load dialects or transformations run.

## Dependencies
The header only forward-declares `mlir::DialectRegistry`, keeping compile-time dependencies small.

## Integration points
`InitFIR.h` calls `fir::acc::registerOpenACCExtensions` from `addFIRExtensions`. OpenACC support interfaces, attribute extensions, and dialect dependencies are made visible through this registration path.

## Risks
If these hooks are omitted, external models declared in OpenACC support headers will not participate in interface dispatch. Transformational attributes may also fail if dialects they generate are not registered.

## Test/build signals
Build confirms declaration visibility. Runtime tests should initialize a registry through FIR support and verify OpenACC transformations recognize FIR attributes, types, and operations.
