# Research: sources/llvm-project/bolt/lib/Passes/PointerAuthCFIAnalyzer.cpp

## Purpose

`PointerAuthCFIAnalyzer.cpp` analyzes AArch64 pointer-authentication return-address state encoded by `.cfi_negate_ra_state`, remember-state, and restore-state CFI annotations. It annotates non-CFI instructions with their inferred RA state so later optimizations can preserve correct unwind information.

## Important APIs/Data Structures

- `PointerAuthCFIAnalyzer::runOnFunction(BinaryFunction &BF)` validates and annotates one function.
- `PointerAuthCFIAnalyzer::runOnFunctions(BinaryContext &BC)` runs the pass in parallel across eligible functions.
- `BF.getInitialRAState()` seeds the state machine.
- A `std::stack<bool>` models CFI remember/restore nesting.
- `MCPlusBuilder` helpers identify signing/authentication instructions, CFI instructions, and MC annotations such as `kNegateState`, `kRememberState`, and `kRestoreState`.

## Control Flow

The per-function pass first checks that pointer signing/authentication instructions in functions containing negate-RA-state CFI have corresponding negate annotations. Missing annotations indicate inconsistent unwind information, so the function is marked ignored under a mutex.

It then walks instructions in layout order, skips CFI instructions, validates that signing occurs only in unsigned state and authentication only in signed state, writes the current RA state annotation to each instruction, and applies any CFI state annotations in operand order for the next instruction. The parallel entry point skips ignored functions and functions that never contained negate-RA-state CFI, counts failures, prints a summary, and warns if at least 10% of analyzed functions are inconsistent.

## Dependencies

The pass depends on `BinaryFunction`, `BinaryContext`, `ParallelUtilities`, target-specific pointer-auth and CFI annotation helpers in `MCPlusBuilder`, and the global verbosity option.

## Integration Points

The analyzer feeds `PointerAuthCFIFixup.cpp`, which expects optimized instructions to carry known RA state and inserts new negate-RA-state CFI at state transitions. It also integrates with function ignore handling so later passes avoid functions with inconsistent pointer-auth unwind state.

## Risks

The state walk assumes layout order reflects the CFI stream and that remember/restore annotations are well nested. Synchronous unwind tables can omit call-site CFI and cause many functions to be ignored. Incorrect operand annotation order would change the resulting state. Because ignored functions are set from parallel workers, the mutex around `BF.setIgnored()` is required.

## Test/Build Signals

Useful signals include AArch64 pac-ret binaries with asynchronous unwind tables, functions using remember/restore CFI, deliberately inconsistent signing/authentication sequences, and binaries compiled without unwind tables that should be skipped. Runtime output reports how many functions ran and how many were ignored, plus a warning about asynchronous unwind-table support when the ignored rate is high.
