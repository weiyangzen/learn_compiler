# Research: sources/llvm-project/bolt/lib/Passes/ReorderFunctions.cpp

## Purpose

`ReorderFunctions.cpp` implements BOLT's global function ordering pass. It assigns final function indices using execution count, hfsort, cache-directed sorting, Pettis-Hansen, random order, or a user-supplied order file.

## Important APIs/Data Structures

- `ReorderFunctions::runOnFunctions()` chooses and runs the selected ordering mode.
- `ReorderFunctions::reorder()` assigns indices from computed `Cluster` results and prints stats.
- `printStats()` computes call-distance metrics from the call graph and assigned addresses.
- `readFunctionOrderFile()` and `assignFunctionOrder()` load and pin user-specified function names.
- `CallGraph Cg`, `Cluster`, and `NodeId` represent function layout inputs.
- Options include `--reorder-functions`, `--function-order`, `--generate-function-order`, `--generate-link-sections`, `--use-edge-counts`, and call-graph tuning flags.

## Control Flow

If a function order file is provided, the pass defaults or coerces the mode to user-compatible behavior and assigns initial indices to listed functions. In hybrid modes, user-ordered functions are pinned first and excluded from call-graph clustering.

For clustering algorithms, it builds and normalizes a call graph over profiled CFG functions. Execution-count mode sorts all functions with profile and padding considerations. Hfsort uses `clusterize()`, cache-directed sorting uses `computeCacheDirectedLayout()`, Pettis-Hansen calls `pettisAndHansen()`, random mode calls `randomClusters()`, and user mode relies on the already assigned file order. After index assignment, the pass marks function order finalized and optionally writes a generated function order file or linker section-order list.

## Dependencies

The pass depends on `HFSort.h`, `BinaryContext`, `BinaryFunction`, call-graph construction, function padding helpers, LTO common-name utilities, LLVM code layout utilities, and standard file I/O.

## Integration Points

It integrates with final BOLT emission order through `BinaryFunction::setIndex()` and `BC.HasFinalizedFunctionOrder`. It consumes call graph information, profile counts, split hot sizes, and user order files, and can emit artifacts for later BOLT or linker runs.

## Risks

User order file resolution is complex because aliases, local suffixes, and LTO suffix stripping can map one line to multiple functions or no function. Hybrid mode must avoid reordering already pinned functions. Call-distance stats rely on estimated function sizes and average call offsets. Deprecated `hfsort+` is remapped to `cdsort`.

## Test/Build Signals

Signals include every `--reorder-functions` mode, hybrid `--function-order` combinations, duplicate or missing names in order files, generated order files, generated linker section lists, and verbosity-driven hfsort stats. Output reports pinned functions, function reordering stats, average call distances, and generated file paths.
