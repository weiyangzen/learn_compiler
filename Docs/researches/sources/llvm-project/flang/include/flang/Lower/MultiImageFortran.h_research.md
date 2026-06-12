# Research: sources/llvm-project/flang/include/flang/Lower/MultiImageFortran.h

## Purpose
`MultiImageFortran.h` declares lowering support for Fortran multi-image features, including synchronization statements, TEAM constructs, coarray allocation/bounds, and coarray expression access.

## Important APIs/Data Structures
- `genSyncAllStatement`, `genSyncImagesStatement`, `genSyncMemoryStatement`, and `genSyncTeamStatement` lower synchronization statements.
- TEAM lowering entry points include `genChangeTeamConstruct`, `genChangeTeamStmt`, `genEndChangeTeamStmt`, and `genFormTeamStatement`.
- `genLowerCoBounds`, `genUpperCoBounds`, and `genAllocateCoarray` support coarray descriptors/allocation.
- `CoarrayExprHelper` exposes `genAddr` and `genValue` for `evaluate::CoarrayRef`.

## Control Flow
The header declares statement-level dispatch points and a helper object that captures converter, symbol map, and location. Implementations are expected to emit MIF dialect operations or runtime calls for synchronization/team behavior and coarray data movement.

## Dependencies
It depends on `AbstractConverter`, FIR box values, MIF dialect ops, parser multi-image nodes, semantic symbols, PFT evaluations, and `SymMap`.

## Integration Points
The lowering bridge dispatches multi-image parser statements here. Coarray expression lowering uses `CoarrayExprHelper` when an expression references remote image data. Allocation code can call `genAllocateCoarray` for coarray allocation specs and STAT/ERRMSG handling.

## Risks
Remote data access semantics, team context, and STAT/ERRMSG behavior are high-risk areas. The helper assumes coarray expressions lower through runtime support, so direct local-address assumptions would be invalid for remote images.

## Test/Build Signals
Tests should cover sync statements, CHANGE TEAM/END CHANGE TEAM/FORM TEAM, coarray allocation with bounds and error handling, and coarray references in expressions. Build coverage should include MIF dialect availability.
