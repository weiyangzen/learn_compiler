# Research: sources/llvm-project/bolt/lib/Passes/ShrinkWrapping.cpp

## Purpose

`ShrinkWrapping.cpp` implements BOLT's callee-saved-register shrink-wrapping optimization. It moves eligible save/restore pairs from hot prologue/epilogue paths into colder regions that actually use the register, reducing dynamic store execution while preserving stack layout, CFG, and CFI correctness.

## Important APIs/Data Structures

- `CalleeSavedAnalysis` identifies candidate saves/restores, records `FrameIndexEntry` data, and annotates instructions by saved/restored register.
- `StackLayoutModifier` tracks movable stack slots, blacklisted regions, collapsed/inserted regions, and pending offset/CFI adjustments.
- `ShrinkWrapping::perform(bool HotOnly)` is the main lifecycle for one function.
- `ShrinkWrapping::WorklistItem` schedules erases, stack-pointer adjustments, and inserted load/store or push/pop operations.
- `PredictiveStackPointerTracking` models stack-pointer state after scheduled but not-yet-applied edits.
- Dominator, liveness, reaching-def/use, stack-reaching-use, stack-pointer-tracking, and stack-allocation analyses drive safety checks.

## Control Flow

`perform()` initializes per-register CFI state, records dynamic instruction/store stats, rejects functions without frame info, optionally filters to hot functions, equalizes block counts, and bails on ambiguous jump tables. It initializes stack layout classification, computes callee-saved candidates, classifies actual CSR uses, prunes parameter registers and unused/unrestored CSRs, computes cold dominated save locations, and schedules movement.

For each candidate register, `moveSaveRestores()` finds a cold save position below the configured threshold, computes restore points from the dominance frontier, splits critical edges when needed, validates push/pop mode, and schedules old save/restore/CFI deletion plus new save/restore insertion. If mixed push/pop feasibility fails, it downgrades the whole function to load/store mode. After scheduling, `StackLayoutModifier` adjusts stack-slot and CFI offsets, insertions are materialized using predictive stack tracking, old instructions are erased or converted into SP adjustments, redundant split-edge blocks are folded, CFI is rebuilt, and branches are fixed.

## Dependencies

The file depends on BOLT frame analysis, dataflow analysis, stack pointer tracking, stack allocation analysis, stack reaching uses, reaching defs/uses, dominator analysis, liveness analysis, MCF block count equalization, target stack-access builders, and command-line options such as `--shrink-wrapping-threshold`, `--time-opts`, and `--equalize-bb-counts`.

## Integration Points

Shrink wrapping is invoked through higher-level frame optimization infrastructure and mutates `BinaryFunction` CFGs, instructions, stack accesses, and DWARF CFI. It may split critical edges, insert dummy nops for dataflow anchoring, update or replay deleted CFI, and call `BF.fixBranches()` after CFG changes.

## Risks

Correctness depends on precise stack-frame understanding. The pass bails or blacklists regions for non-simple stack accesses, caller-stack parameters, stack arithmetic, ambiguous jump tables, mismatched restores, multiple saves, local definitions, cross-function stack uses, and conflicting stack slots. Push/pop mode is especially sensitive because stack layout changes affect all lower/upper stack references and CFI offsets. Critical-edge splitting and later folding must keep jump-table entries and branch metadata consistent.

## Test/Build Signals

Useful signals include functions with simple CSR spills, cold dominated use regions, restores on dominance frontiers, critical edges, frame-pointer and stack-pointer based frames, push/pop prologues, load/store spills, landing pads/invokes, ambiguous jump tables, and split hot/cold functions. Runtime stats report spills moved by load/store versus push/pop mode, dynamic store reductions, and failed estimated reductions.
