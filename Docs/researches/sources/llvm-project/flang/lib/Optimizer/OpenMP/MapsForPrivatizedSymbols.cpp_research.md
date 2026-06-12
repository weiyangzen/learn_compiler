# Research: sources/llvm-project/flang/lib/Optimizer/OpenMP/MapsForPrivatizedSymbols.cpp

## Purpose

`MapsForPrivatizedSymbols.cpp` implements a pass that creates `omp.map.info` operations for privatized symbols that still need device-side descriptor data. A typical case is an allocatable variable in a `private` clause on `omp.target`, where the descriptor must be mapped separately so device code can use it.

## Important APIs and Data Structures

- `MapsForPrivatizedSymbolsPass` is the generated pass implementation.
- `createMapInfo(Location, Value, FirOpBuilder &)` builds a map for a privatized value and chooses bounds, capture kind, and map flags.
- `addMapInfoOp()` appends a map to an `omp.target` map operand list and inserts the matching region block argument.
- `addMapInfoOps()` applies that insertion for a collected vector.
- `needsBoundsOps()` detects dynamic-size values requiring explicit OpenMP bounds.
- `genBoundsOps()` derives `omp.map.bounds` values from FIR/HLFIR extended-value information.

## Control Flow

The pass walks `omp.target` operations. For each private variable, it looks up the associated `omp.private` privatizer symbol and skips privatizers that do not require maps. For each needed map, it creates an `omp.map.info` before the target op, records the index to be stored in `private_maps`, and defers operand insertion until after the walk. If a privatized descriptor is an SSA `fir.box` or `fir.boxchar`, the pass allocates stack storage and stores the descriptor so the mapping can use its address.

## Dependencies

The file depends on FIR builders, directive-common utilities, HLFIR tools, FIR type and kind mapping support, OpenMP dialect ops/interfaces, MLIR symbol tables, LLVM data layout through `FirOpBuilder`, and debug support.

## Integration Points

The OpenMP FIR pipeline runs this before `MapInfoFinalizationPass`. The maps produced here are intentionally descriptor-oriented; finalization later expands descriptor maps into base-address/member mappings. The pass integrates with `omp.target` private operands, private symbol references, `private_maps` attributes, and target region block-argument layout.

## Risks

The TODOs note that the pass does not yet check for pre-existing maps and only handles `omp.target`. Stack materialization for descriptors must happen in the function alloca block and must preserve insertion points. Capture kind depends on target data layout; wrong by-copy/by-ref classification can alter ABI behavior. Bounds generation must agree with finalization, or descriptor data may be incomplete on the device.

## Test and Build Signals

Build signals include successful OpenMP transform compilation and availability of the generated pass. Tests should cover private allocatables and pointers on `omp.target`, descriptor values vs descriptor references, dynamic-size bounds, scalar and character by-copy cases, `private_maps` index contents, target block-argument insertion order, and interaction with the subsequent map-info finalization pass.
