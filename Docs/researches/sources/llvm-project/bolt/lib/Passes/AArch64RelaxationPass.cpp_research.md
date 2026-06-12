# Research: sources/llvm-project/bolt/lib/Passes/AArch64RelaxationPass.cpp

## Purpose
`AArch64RelaxationPass.cpp` implements an AArch64-specific BOLT pass that re-expands linker-relaxed address materialization instructions. It replaces non-local `ADR` and literal-load GPR forms with `ADRP`-based materializations when relocations are available, preserving correctness when later BOLT layout changes move targets out of short-range encodings.

## Important APIs/Data Structures
- `AArch64RelaxationPass::runOnFunctions(BinaryContext &BC)` is the pass entry point.
- `AArch64RelaxationPass::runOnFunction(BinaryFunction &BF)` scans each `BinaryBasicBlock` and edits `MCInst` sequences.
- `BinaryContext::MIB` supplies target queries and constructors such as `isADR`, `isLoadLiteralGPR`, `getTargetSymbol`, `undoAdrpAddRelaxation`, and `createAdrpLdr`.
- `BinaryFunction::IslandInfo` prevents relaxation for symbols managed by constant islands or proxy symbols.
- The file-level `PassFailed` flag communicates fatal per-function failure back to the parallel pass driver.

## Control Flow
The pass exits early unless `-aarch64-relaxation` is enabled and `BC.HasRelocations` is true. It then runs over functions in parallel with `SP_TRIVIAL`. For each instruction, it identifies `ADR` or supported literal loads, extracts the target symbol, skips island symbols, and skips same-fragment references that can remain short. If relaxation is needed, it creates an `ADRP` materialization sequence under `BC.scopeLock()`. The pass consumes a nearby NOP when possible; if no NOP exists in a non-simple function, it emits a fatal BOLT error because adding instructions could invalidate undetected jump-table offsets.

## Dependencies
This file depends on BOLT core IR (`BinaryFunction`, `BinaryBasicBlock`, `BinaryContext`), AArch64 logic exposed through `MCPlusBuilder`, and `ParallelUtilities` for concurrent execution. It also depends on command-line state from `bolt/Utils/CommandLineOpts.h`.

## Integration Points
The pass fits into the relocation-enabled AArch64 rewrite pipeline before final emission and branch sizing. It mutates instruction streams in-place, relies on linker-inserted NOPs for non-simple functions, and interacts with constant-island handling through `BinaryFunction::hasIslandsInfo()`.

## Risks
- `PassFailed` is static global state, so repeated pass-manager runs in one process would retain failure state.
- The pass only handles `ADR` and a subset of literal GPR loads; other PC-relative load forms remain a TODO.
- Non-simple functions without a removable NOP fail hard to avoid silent offset corruption.
- Threaded mutation requires scoped locking for MC context operations; missed locks around symbol-expression creation would be unsafe.

## Test/Build Signals
Build coverage comes from the `LLVMBOLTPasses` target in `CMakeLists.txt`. Behavioral tests should use AArch64 binaries with relocations and relaxed `ADR`/literal load sequences, including same-function same-fragment references, constant-island symbols, non-simple functions with and without padding NOPs, and out-of-range post-layout references.
