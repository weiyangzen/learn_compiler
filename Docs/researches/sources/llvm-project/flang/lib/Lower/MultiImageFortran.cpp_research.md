# Research: sources/llvm-project/flang/lib/Lower/MultiImageFortran.cpp

## Purpose

`MultiImageFortran.cpp` lowers image-related Fortran constructs to Multi-Image Fortran FIR operations. It covers synchronization statements, team-related statements, coarray allocation metadata, and stubs for coarray expression address/value lowering.

## Important APIs/Data Structures

- Public synchronization lowerers are `genSyncAllStatement`, `genSyncImagesStatement`, `genSyncMemoryStatement`, and `genSyncTeamStatement`.
- Team entry points include `genChangeTeamConstruct`, `genChangeTeamStmt`, `genEndChangeTeamStmt`, and `genFormTeamStatement`.
- Coarray bound helpers are `genLowerCoBounds`, `genUpperCoBounds`, and local `genCoBounds`.
- `genAllocateCoarray` emits `mif::AllocCoarrayOp` for coarray allocation and returns an optional status temporary.
- `CoarrayExprHelper::genAddr` and `CoarrayExprHelper::genValue` are present but currently TODO.
- MIF builder operations used here include `mif::SyncAllOp`, `SyncImagesOp`, `SyncMemoryOp`, `SyncTeamOp`, `ChangeTeamOp`, `EndTeamOp`, `FormTeamOp`, and `AllocCoarrayOp`.

## Control Flow

Every implemented statement lowering starts by getting the current MLIR location and calling `converter.checkCoarrayEnabled()`. Synchronization lowerers gather optional `STAT` and `ERRMSG` addresses, lower any required expression operands, and create the matching `mif::...Op`.

`genSyncImagesStatement` treats `SYNC IMAGES(*)` as an unset image-set value and expression image sets as boxed values. `genSyncTeamStatement` boxes the team value before creating `SyncTeamOp`.

`genChangeTeamStmt` manually scans `STAT` and `ERRMSG`, rejects nonempty coarray association lists with a TODO, boxes the team value, and returns the created `ChangeTeamOp`. `genEndChangeTeamStmt` scans `STAT`/`ERRMSG` and creates `EndTeamOp`. `genFormTeamStatement` scans form-team specs for `NEW_INDEX`, `STAT`, and `ERRMSG`, lowers the team number and team variable, and creates `FormTeamOp`.

`genLowerCoBounds` and `genUpperCoBounds` build temporary i64 arrays, populate co-lower or co-upper bounds from semantic coshape data with defaults, and box those temporaries. `genCoBounds` does the analogous work from an `ALLOCATE` coarray spec, returning boxed lower and upper cobound arrays.

`genAllocateCoarray` creates a status temporary only when `STAT` is present, chooses explicit allocation cobounds or symbol-derived cobounds, resolves a unique name from `mif::getFullUniqName(addr)` or `converter.mangleName(sym)`, emits `AllocCoarrayOp`, and returns the status storage.

## Dependencies

The file depends on `MultiImageFortran.h`, `AbstractConverter`, lower support utilities, `SymbolMap`, `FirOpBuilder`, `MIFCommon`, parser statement nodes, semantic expression utilities, FIR sequence/coordinate/store/box operations, and TODO support.

## Integration Points

- The lowering bridge calls these functions for coarray synchronization, team, and allocation constructs.
- Coarray enablement is centralized through `converter.checkCoarrayEnabled()`, so driver flags or target support gate these paths.
- `converter.genStatAndErrmsg`, `genExprBox`, `genExprValue`, and `genExprAddr` provide lowered operands and variable addresses.
- MIF ops are the handoff point to later lowering or runtime expansion of multi-image semantics.
- Allocation integrates with symbol mangling and MIF unique-name extraction for identifying allocated coarrays.

## Risks

- Several features are incomplete: `CHANGE TEAM` constructs, coarray association lists, and coarray expression address/value lowering all hit TODO paths.
- `genLowerCoBounds` and `genUpperCoBounds` emit errors for allocatable or pointer symbols, so callers must use allocation-spec lowering for those cases.
- `genUpperCoBounds` appears to populate upper cobounds from coshape lower-bound expressions when explicit values are available, matching the local code but worth reviewing against intended coshape semantics.
- Bound arrays use `corank - 1` for upper cobounds, so zero or malformed corank assumptions would be dangerous if semantics ever allowed them through.
- Manual `STAT`/`ERRMSG` scanning in team routines duplicates converter helper behavior used elsewhere and could drift.

## Test/Build Signals

- Build coverage should compile MIF operation creation and coarray lowering headers.
- Lowering tests should cover `SYNC ALL`, `SYNC IMAGES(*)`, `SYNC IMAGES` with expression image sets, `SYNC MEMORY`, `SYNC TEAM`, `CHANGE TEAM` statement lowering without associations, `END TEAM`, `FORM TEAM`, and coarray `ALLOCATE` with and without explicit cobounds.
- Negative tests should verify TODO or diagnostic behavior for full `CHANGE TEAM` constructs, coarray association lists, allocatable/pointer bound helper misuse, and coarray expression references.
- FIR/MIF checks should validate operand order for `STAT`, `ERRMSG`, team values, image sets, lower/upper cobound boxes, unique names, and allocation status temporaries.
