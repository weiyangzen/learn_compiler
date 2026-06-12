# Research: sources/llvm-project/bolt/include/bolt/Passes/LivenessAnalysis.h

## Purpose
Implements backward register liveness analysis over BOLT instructions. It computes which physical registers are live before instruction execution, accounting for calls, ABI assumptions, aliases, implicit operands, and clean-register idioms.

## Important APIs/Data Structures
`LivenessAnalysis` derives from `DataflowAnalysis` with `BitVector` register state and backward direction. It stores a `RegAnalysis` reference and the target register count. State bits represent machine registers and aliases.

## Control Flow
The analysis starts with empty live sets, unions successor states, kills registers written by an instruction, and gens explicit/implicit register uses. Calls use `RegAnalysis`; conservative call data falls back to default live-outs and ABI-derived dead caller-saved assumptions when enabled.

## Dependencies
Depends on `DataflowAnalysis.h`, `RegAnalysis`, `MCInstrDesc`, `MCPlusBuilder` register-use/clobber helpers, target register info, and command-line options such as ABI assumptions.

## Integration Points
Used by passes that need live-in/live-out reasoning, including register reassignment, tail duplication propagation, shrink wrapping, and dataflow manager clients. `RegStatePrinter` can render register bit vectors.

## Risks
Conservative call handling can reduce optimization or, if too optimistic, break live register preservation. Alias handling and implicit operands must be complete for the target architecture.

## Test/Build Signals
Signals include expected live sets around calls, clean XOR idioms, flags, and implicit operands; no missed live register in transformation tests; and stable annotation output named `LivenessAnalysis`.
