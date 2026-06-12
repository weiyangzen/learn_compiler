# Research: sources/llvm-project/bolt/include/bolt/Passes/RegReAssign.h

## Purpose
Declares a register reassignment pass that swaps or re-ranks registers to reduce encoding size or improve register usage. It supports aggressive and conservative processing modes backed by register and call graph analyses.

## Important APIs/Data Structures
`RegReAssign` stores register scores/ranks, bit vectors for classic registers, callee-saved registers, CSR classes, and GP registers. It owns `RegAnalysis` and `BinaryFunctionCallGraph` hooks, changed-function set, and static/dynamic byte savings counters.

## Control Flow
`runOnFunctions()` sets up aggressive or conservative analysis, ranks registers per function, performs swaps or conservative passes, and records changed functions plus byte savings.

## Dependencies
Depends on `BinaryFunctionCallGraph.h`, `BinaryPasses.h`, `RegAnalysis.h`, target register classes, and instruction rewriting helpers.

## Integration Points
Interacts with function-level register clobber/use summaries and target encoding sizes. It marks changed functions for printing and can affect later liveness and frame analyses.

## Risks
Register swaps must respect ABI, callee-saved conventions, aliases, and implicit operands. Aggressive mode has a larger correctness surface than conservative mode.

## Test/Build Signals
Signals include byte-savings counters, changed-function dumps with valid rewritten registers, preserved ABI behavior across calls, and liveness tests around implicit register use.
