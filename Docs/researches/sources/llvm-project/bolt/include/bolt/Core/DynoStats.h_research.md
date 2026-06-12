# Research: sources/llvm-project/bolt/include/bolt/Core/DynoStats.h

## Purpose
`DynoStats.h` declares runtime-profile-derived statistics for BOLT functions and programs. It summarizes executed branches, calls, instructions, memory operations, jump-table activity, unknown indirect branches, and AArch64 veneer calls, then supports comparison and reporting before and after optimization phases.

## Important APIs and Data Structures
`DynoStats` owns a fixed `Stats` array indexed by the `Category` enum generated from macros. Some categories are raw counters and others are derived expressions, such as all branches, taken branches, and conditional branch totals. `OpcodeHistogramTy` maps opcodes to executed counts and high-count source locations through `MaxOpcodeHistogramTy`.

Key APIs are `operator[]` for raw and derived stat reads, `print`, arithmetic/comparison operators, `lessThan`, `Description`, `operator+`, `getDynoStats(BinaryFunction &)`, program-wide `getDynoStats(Funcs, IsAArch64)`, and `callWithDynoStats`.

## Control Flow
Per-function statistics are computed by `getDynoStats(BinaryFunction &)`, which expects branches to be synchronized with the CFG. Program-wide stats iterate over simple functions and accumulate. `callWithDynoStats` optionally snapshots stats, runs a transformation callback, recomputes stats, and prints a before/after report if enabled.

## Dependencies
The header depends on `BinaryFunction`, LLVM `ArrayRef`, `MCInstPrinter`, raw streams, and STL map/unordered_map. It is included by the pass layer to set and print program-wide dynamic statistics.

## Integration Points
`BinaryPasses.h` uses this file in `DynoStatsSetPass` and `DynoStatsPrintPass`. Optimization passes can wrap transformations with `callWithDynoStats`. Profile readers and CFG maintenance indirectly affect correctness because branch and execution counts feed these metrics.

## Risks
Derived stat categories depend on recursive `operator[]` expressions; adding categories incorrectly can create invalid arithmetic or recursion. Some ratios in downstream users may divide by zero if callers do not guard empty counters. The file notes that branch stats require branch instructions and CFG to be in sync, so calling before `fixBranches()` can produce misleading results.

## Test and Build Signals
Relevant tests include BOLT dynostats output, pass pipeline reporting, profile-driven transformations, and AArch64-specific stats. Build risks are low, but macro changes can break enum/description array alignment. Runtime signals are unexpected "no change" reports or inconsistent branch totals after transformations.
