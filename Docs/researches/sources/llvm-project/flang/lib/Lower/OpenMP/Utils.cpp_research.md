# Research: sources/llvm-project/flang/lib/Lower/OpenMP/Utils.cpp

## Purpose

`Utils.cpp` implements shared OpenMP lowering helpers for Flang. It handles clause inspection, object-to-operand lowering, loop metadata extraction, derived-type member map composition, implicit default mapper decisions, task affinity address/length generation, iterator-dependent affinity indexing, and several small diagnostics/TODO gates.

The file is a bridge between parsed OpenMP clause objects, Fortran semantics/evaluate symbols, PFT loop structure, and FIR/HLFIR/MLIR OpenMP operations.

## Important APIs and Data Structures

- `treatIndexAsSection` is a command-line option that controls whether data-clause expressions like `a(N)` are treated as `a(N:N)` when building bounds.
- `requiresImplicitDefaultDeclareMapper` decides whether a derived type needs an implicit mapper, currently for ISO C interoperable types or types containing allocatable components directly or recursively.
- `OmpMapParentAndMemberData` stores child map placement indices and `omp.map.info` operations for mapped derived-type members.
- `generateMemberPlacementIndices`, `gatherObjectsOf`, `createParentSymAndGenIntermediateMaps`, and `insertChildMapInfoIntoParent` form the derived-type member mapping pipeline.
- `getCollapseValue`, `getNestedDoConstruct`, and `collectLoopRelatedInfo` extract loop bounds, steps, induction variables, collapse counts, and tile sizes for OpenMP loop operations.
- `genAffinityAddr`, `genElementSizeInBytes`, `genAffinityLen`, `getIteratorElementIndices`, and `genIteratorCoordinate` support OpenMP task affinity lowering.
- `genObjectList`, `gatherFuncAndVarSyms`, `getIterationVariableSymbol`, `getLoopVarType`, `hasIteratorIVReference`, and `defaultMangler` are smaller utilities used by directive lowering.

## Control Flow

Map lowering starts from OpenMP `Object` values. `gatherObjectsOf` walks from a selected derived-type member back to the base object, then reverses the list so later code can access members from parent to child. `generateMemberPlacementIndices` finds each component's ordinal position in the parent `fir.record`. `createParentSymAndGenIntermediateMaps` starts at the parent address, generates coordinate operations through arrays and records, emits intermediate `omp.map.info` operations for descriptor-bearing members, strips data-transfer bits from intermediate maps, and returns the final member address for the main map. `insertChildMapInfoIntoParent` then attaches child maps and index attributes to an existing parent map or synthesizes a partial parent map if the parent was not explicitly mapped.

Loop lowering flows through `collectLoopRelatedInfo`. It rejects `DO CONCURRENT` inside worksharing loops, reads `collapse` or tiling size information, walks nested `DoConstruct` evaluations, lowers lower/upper/step expressions, records induction-variable symbols, computes the widest induction type, and converts all loop bounds and steps to a 32-bit or 64-bit OpenMP-compatible integer type.

Affinity lowering first normalizes entity-like HLFIR/FIR values to raw storage addresses with `genAffinityAddr`. It computes element size from descriptors, character length, data layout, or conservative zero for unsupported PDT/assumed-rank cases. `genAffinityLen` returns scalar size, section span times element size, or whole-array element count times element size. Iterator-dependent objects are scanned for induction-variable references, lower their subscripts or triplet lower bounds, and build `fir.array_coor` coordinates.

## Dependencies

The file depends on `ClauseFinder`, OpenMP clause model classes, parser OpenMP utilities, semantic symbol/type queries, evaluate folding/symbol collection, PFT evaluations, `AbstractConverter`, `StatementContext`, FIR/HLFIR builders, DirectiveCommon address/bounds helpers, OpenMP dialect operations, and `PrivateReductionUtils` for shape-shift construction.

It also depends on MLIR data layout for byte sizes, FIR record/sequence/box typing, HLFIR entity utilities, and `utils::openmp::createMapInfoOp` for constructing `omp.map.info` operations.

## Integration Points

- OpenMP lowering code calls these helpers when translating `map`, `declare target`, `collapse`, loop-associated clauses, `lastprivate`, tile constructs, task affinity, and iterator modifiers.
- Derived-type mapping integrates with FIR record layout from type lowering: member indices must match record component ordering.
- The helper calls `gatherDataOperandAddrAndBounds` from directive-common lowering, so OpenMP map and bounds semantics stay aligned with other directive data operand handling.
- `collectLoopRelatedInfo` consumes PFT structure created by `PFTBuilder.cpp`; malformed or unexpected nested evaluations trigger assertions.
- `genAffinityLen` and iterator-coordinate helpers feed OpenMP task operations that require address and byte-length operands.

## Risks

Derived-type member mapping is sensitive to descriptor, pointer, allocatable, array-subscript, and SSA dominance details. Duplicate intermediate maps are deliberately suppressed, but missing a descriptor map can leave device mappings incomplete, while duplicate parent/member maps can break runtime behavior.

Array subscript support in intermediate map generation is limited: triplet indexing in `generateArrayIndices` is a TODO, and non-box array coordinates subtract one for Fortran indexing with a FIXME about unusual lower bounds. Affinity byte sizes return zero for PDTs with length parameters and assumed-rank entities, which is conservative but may produce incomplete runtime hints.

Loop collection assumes canonical nested `DoConstruct` shape and only supports 32-bit or 64-bit loop variables after conversion. Values wider than 64 bits are narrowed with a warning. `Do Concurrent` in worksharing loop constructs is still TODO.

## Test and Build Signals

Useful tests should cover derived-type member maps with nested components, allocatable/pointer descriptors, explicit parent maps, implicit partial parent maps, duplicate child maps, user-defined mapper removal on parents with explicit children, arrays of derived types, boxed arrays with non-default lower bounds, and the `present` map flag exception.

Loop tests should verify `collapse`, nested compiler directives, tiled loop sizes, default and explicit steps, narrow and over-wide induction variables, and unsupported `DO CONCURRENT` diagnostics. Affinity tests should cover scalars, whole arrays, array sections, characters, boxed descriptors, iterator-dependent subscripts, triplet lower bounds, and unsupported vector subscripts.
