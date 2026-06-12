# Research: sources/llvm-project/bolt/lib/Passes/PointerAuthCFIFixup.cpp

## Purpose

`PointerAuthCFIFixup.cpp` repairs pointer-authentication CFI after BOLT layout transformations. It inserts `NegateRAState` CFI instructions wherever consecutive non-CFI instructions in a function fragment have different inferred return-address states.

## Important APIs/Data Structures

- `PointerAuthCFIFixup::runOnFunction()` performs the fixup for one function.
- `inferUnknownStates()`, `fillUnknownStateInBB()`, and `fillUnknownStubs()` fill missing RA-state annotations created by new BOLT instructions.
- `coverFunctionFragmentStart()` emits an initial negate CFI when a fragment begins in signed state.
- `getFirstKnownRAState()`, `isUnknownBlock()`, and `markUnknownBlock()` classify and fill basic blocks.
- Static `PassFailed` converts per-function unknown-state errors into a fatal pass result.

## Control Flow

The pass skips empty functions and functions without CFG state. It first infers missing RA states inside blocks, then fills all-unknown stub blocks in function-fragment layout order using either the function entry state or the previous non-CFI instruction's state. For every fragment, it covers the first non-empty block if it starts signed, then walks consecutive non-CFI instructions and inserts `MCCFIInstruction::createNegateRAState()` whenever the current state differs from the previous state.

The parallel entry point skips ignored functions and functions that did not originally contain negate-RA-state CFI, counts modified functions, reports coverage, and returns a fatal BOLT error if any worker observed an unknown RA state after inference.

## Dependencies

This pass depends on RA-state annotations produced by `PointerAuthCFIAnalyzer.cpp`, `BinaryFunction` CFG/layout fragments, `FunctionFragment` iteration, `ParallelUtilities`, and CFI insertion through `BinaryFunction::addCFIInstruction()`.

## Integration Points

It runs after optimizations and function splitting, which is why it operates inside `FunctionFragment` boundaries rather than across the entire function. Its output is DWARF CFI that keeps pac-ret unwinding synchronized with the optimized instruction layout.

## Risks

The pass assumes every non-CFI instruction has a recoverable RA state after inference. Empty fragments and empty basic blocks need special handling; `coverFunctionFragmentStart()` assumes a non-empty fragment has at least one non-empty block. Stubs with incorrect unwind info are intentionally filled from surrounding state, which preserves consistency but cannot fully repair missing unwind details. `PassFailed` is a process-wide static flag used by parallel workers.

## Test/Build Signals

Signals include BOLT runs on AArch64 pac-ret binaries with split functions, new BOLT-generated stub blocks, fragment starts in signed state, and state transitions within a fragment. Runtime output includes `BOLT-INFO: rewritten pac-ret DWARF info in ... functions`; fatal failures report unknown RA state after inference.
