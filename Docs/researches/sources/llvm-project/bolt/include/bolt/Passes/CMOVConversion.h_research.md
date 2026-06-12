# Research: sources/llvm-project/bolt/include/bolt/Passes/CMOVConversion.h

## Purpose
`CMOVConversion.h` declares a pass that converts eligible branch-and-move hammocks into conditional move instructions when profile data suggests the branch is poorly predictable. It targets cases where BOLT's LBR/misprediction information can make better choices than compiler-time heuristics.

## Important APIs and Data Structures
`CMOVConversion` derives from `BinaryFunctionPass`. Its nested `Stats` tracks static and dynamic possible conversions, performed conversions, possible mispredictions, and removed mispredictions. It provides aggregation, ratio helpers, and `dumpTo`. The pass owns global stats and a private `runOnFunction`.

## Control Flow
`runOnFunctions` scans functions and calls `runOnFunction`. The per-function implementation identifies empty/move hammock patterns, evaluates profitability using branch misprediction information, rewrites to `cmovcc` where appropriate, and updates statistics.

## Dependencies
The header depends on `BinaryPasses.h`, which brings in pass infrastructure, `BinaryFunction`, `BinaryContext`, raw streams, and command-line support.

## Integration Points
The pass relies on target support for recognizing conditional moves and converting move instructions through `MCPlusBuilder`. It uses CFG shape, profile counts, branch misprediction data, and later branch-fixup/finalization passes to maintain valid control flow.

## Risks
The header notes that branch bias and misprediction rate differ; converting predictable branches can hurt due to flag and operand dependencies. Pattern matching must ensure semantic equivalence, especially with memory operands or side effects. Ratio helpers divide by counters and require nonzero denominators in reporting code.

## Test and Build Signals
Signals include X86 CMOV conversion tests with profile data, hammock CFG tests, and stats output checks. Runtime regressions would appear as changed branch counts, bad CFG, or performance loss on predictable branches.
