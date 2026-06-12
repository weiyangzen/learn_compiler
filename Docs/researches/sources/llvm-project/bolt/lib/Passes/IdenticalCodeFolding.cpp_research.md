# Research: sources/llvm-project/bolt/lib/Passes/IdenticalCodeFolding.cpp

## Purpose
`IdenticalCodeFolding.cpp` implements BOLT's identical code folding pass. It finds functions with equivalent CFGs and instruction streams, then folds duplicate functions into a canonical parent to save code size. A safe mode avoids folding functions whose addresses are taken.

## Important APIs/Data Structures
- `IdenticalCodeFolding::runOnFunctions(BinaryContext &BC)` is the main driver.
- `IdenticalCodeFolding::shouldOptimize` filters unknown-control-flow, already folded, SDT marker, pseudo, unsafe address-taken, and non-optimizable functions.
- `isIdenticalWith` compares CFG, block order, instructions, symbols, jump tables, and LSDA tables.
- `equalJumpTables` compares jump-table metadata and target layout indices.
- `KeyHash`, `KeyCongruent`, and `KeyEqual` back congruent and identical bucket maps.
- `analyzeDataRelocations`, `analyzeFunctions`, and `markFunctionsUnsafeToFold` identify address-taken functions for safe ICF.

## Control Flow
In safe mode, the pass first marks address-taken functions by scanning vtable-aware data relocations and non-call/non-branch instruction references. It hashes optimizable functions, optionally using DFS order, and creates congruent buckets keyed by hash plus a relaxed comparison that allows references to potentially foldable functions. It repeatedly partitions each congruent bucket into exact identical buckets, folds twins into the lowest-numbered parent, removes folded children from candidates, and continues until an iteration folds nothing. Finally it flattens fold chains so each child points directly at the root parent and prints savings statistics.

## Dependencies
The file depends on `BinaryFunction`, `BinaryBasicBlock`, jump-table and LSDA metadata, `BinaryContext::foldFunction`, hash utilities, `MCPlusBuilder::equals`, relocation and binary-data APIs, `ParallelUtilities`, LLVM thread pool, command-line options, and timers.

## Integration Points
ICF integrates with function hashing, relocation analysis, profile counts, output emission, and function symbol resolution. It must avoid hot-text mover functions because those need section placement semantics. It also needs layout indices to be updated consistently before comparison.

## Risks
- Equivalence is strict for CFG/layout and instruction operands but intentionally relaxed during congruence iterations; bugs here can misfold non-equivalent functions.
- Safe ICF only has explicit architecture support warning for x86/AArch64; other targets may be less reliable.
- Multi-entry functions and functions with constant islands are skipped due to comparison complexity.
- Parallel folding shares counters and mutates buckets, requiring careful thread-pool synchronization.
- Vtable filtering assumes vtable symbol naming patterns and address granularity.

## Test/Build Signals
Tests should cover exact identical folding, congruent recursive/reference cycles, non-identical symbols, jump-table equality and inequality, LSDA table mismatch, safe-mode address-taken exclusion, vtable relocation exceptions, hot-text mover exclusion, DFS ordering, chain flattening, and deterministic parent selection. Build coverage is through `LLVMBOLTPasses`.
