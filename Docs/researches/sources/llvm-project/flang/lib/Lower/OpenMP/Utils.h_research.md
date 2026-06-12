# Research: sources/llvm-project/flang/lib/Lower/OpenMP/Utils.h

## Purpose

`Utils.h` declares the shared OpenMP lowering utility surface used by Flang's OpenMP lowering implementation. It exposes helpers for declare-target symbol capture, map-info parent/member tracking, loop metadata collection, affinity lowering, iterator handling, implicit mapper naming, and object list conversion.

The header is intentionally lightweight but central: it defines data structures that multiple OpenMP lowering files use to exchange semantic symbols, MLIR values, and OpenMP dialect metadata.

## Important APIs and Data Structures

- `DeclareTargetCaptureInfo` groups a `DeclareTargetCaptureClause`, a semantic symbol, and an `automap` flag for declare-target processing.
- `OmpMapParentAndMemberData` stores child placement index vectors and child `mlir::omp::MapInfoOp` values for a mapped parent object. Its `isDuplicateMemberMapInfo` and `addChildIndexAndMapToParent` methods manage duplicate detection and insertion.
- `insertChildMapInfoIntoParent`, `generateMemberPlacementIndices`, `isMemberOrParentAllocatableOrPointer`, and `createParentSymAndGenIntermediateMaps` are the public derived-type mapping helpers.
- `IteratorRange` carries iterator lower bound, upper bound, step, and optional induction-variable symbol for iterator clauses.
- Loop APIs include `getLoopVarType`, `getIterationVariableSymbol`, `getNestedDoConstruct`, `getCollapseValue`, and two overloads of `collectLoopRelatedInfo`.
- Affinity and iterator APIs include `genElementSizeInBytes`, `genAffinityAddr`, `genAffinityLen`, `hasIteratorIVReference`, `getIteratorElementIndices`, and `genIteratorCoordinate`.
- `treatIndexAsSection` is declared as an external command-line option shared with the implementation.

## Control Flow

This header does not implement the main control flow, but it defines the contracts that organize OpenMP lowering. Map lowering code accumulates parent-to-member state in `OmpMapParentAndMemberData`, then calls insertion helpers to attach child map operands to parent `omp.map.info` operations. Loop lowering asks for nested `DoConstruct` evaluations, collapse values, loop bounds, and converted loop-variable types before building OpenMP loop operation operands.

Affinity lowering code uses object references and HLFIR entities to compute raw addresses, byte lengths, and iterator-driven coordinates. Declare-target lowering collects symbols into `DeclareTargetCaptureInfo` records before applying the corresponding OpenMP capture clauses.

## Dependencies

The header depends on Flang OpenMP clause wrappers, HLFIR tools, MLIR OpenMP dialect types, MLIR value/location classes, LLVM command-line support, and forward declarations for FIR builders, record types, semantic symbols, parser OpenMP objects, PFT evaluations, statement contexts, and abstract conversion.

Because it exposes `mlir::omp::MapInfoOp`, `mlir::omp::LoopRelatedClauseOps`, `hlfir::Entity`, and semantic symbols in its signatures, users must already be operating in the lowering layer with access to both semantic analysis and MLIR builders.

## Integration Points

- OpenMP directive lowering includes this header for shared clause and operand helpers.
- Map clause lowering uses `OmpMapParentAndMemberData` to defer parent/child assembly until all child maps are known.
- Loop directive lowering uses `collectLoopRelatedInfo` to populate OpenMP loop operation operands and collect induction variables.
- Task affinity lowering uses the address, length, iterator reference, and coordinate helpers declared here.
- Implicit default mapper generation uses `requiresImplicitDefaultDeclareMapper` and `defaultMangler` to decide and name mapper operations.

## Risks

The API exposes mutable vectors and maps by reference, so callers must maintain matching order between map operands, map objects, member maps, and index attributes. Several functions assume valid semantic symbols and canonical PFT shapes; misuse can lead to assertions rather than recoverable diagnostics.

The derived-type mapping contract relies on member placement indices matching FIR record layout. Any divergence between semantic component order and record construction would affect map member attachment. Affinity helpers return raw MLIR values with assumptions about HLFIR entity validity and descriptor handling, so callers must pass the right object/entity form.

## Test and Build Signals

Build coverage should ensure all declarations stay synchronized with `Utils.cpp` and that downstream OpenMP lowering files compile after signature changes. Functional tests should exercise callers rather than the header directly: declare-target capture lists, map clauses with parent/member relations, loop collapse and tiling, lastprivate modifier diagnostics, mapper naming, affinity address/length operands, and iterator-dependent affinity objects.
