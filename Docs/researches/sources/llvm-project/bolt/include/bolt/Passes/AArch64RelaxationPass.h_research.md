# Research: sources/llvm-project/bolt/include/bolt/Passes/AArch64RelaxationPass.h

## Purpose
`AArch64RelaxationPass.h` declares a BOLT pass that rewrites vulnerable AArch64 non-local `ADR` and literal `LDR` forms into wider `ADRP + ADD/LDR` sequences. The motivation is that linker relaxation may have shortened sequences to instructions with roughly +/-1 MB range, which can overflow after BOLT changes code layout.

## Important APIs and Data Structures
`AArch64RelaxationPass` derives from `BinaryFunctionPass`. It implements `getName`, `runOnFunctions`, and a per-function helper `runOnFunction`. The constructor accepts the print-pass option and forwards it to the base pass.

## Control Flow
The pass entry point receives `BinaryContext`, scans functions, and invokes `runOnFunction` on eligible functions. The implementation is expected to detect affected non-local address materialization instructions and replace them with target-specific relaxed instruction sequences.

## Dependencies
The header depends on `BinaryPasses.h`, which supplies `BinaryFunctionPass`, `BinaryContext`, `BinaryFunction`, and LLVM `Error`.

## Integration Points
This pass integrates with the AArch64 `MCPlusBuilder` methods that undo ADRP/ADD relaxation or create ADRP+LDR sequences. It belongs in the pass pipeline before final layout/emission so instruction sizes and branch distances are safe.

## Risks
Incorrectly relaxing local or already-safe instructions can bloat code or change semantics. Missing a non-local relaxed instruction can produce out-of-range relocations after layout. The pass is AArch64-specific and should not run on other targets.

## Test and Build Signals
Signals include AArch64 BOLT tests involving linker-relaxed ADR/LDR instructions, large code layouts, and erratum-related cases. Build issues would follow pass-base signature changes or AArch64 builder API changes.
