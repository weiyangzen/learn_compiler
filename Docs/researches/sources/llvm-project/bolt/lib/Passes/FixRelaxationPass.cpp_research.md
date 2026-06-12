# Research: sources/llvm-project/bolt/lib/Passes/FixRelaxationPass.cpp

## Purpose
`FixRelaxationPass.cpp` implements `FixRelaxations`, an AArch64 relocation-mode pass that repairs symbol references in `ADRP+ADD` sequences produced from linker relaxation. It corrects `ADRP` operands that still point at the synthetic GOT-zero symbol when the paired `ADD` names the real target symbol.

## Important APIs/Data Structures
- `FixRelaxations::runOnFunctions(BinaryContext &BC)` gates on AArch64 and relocations.
- `FixRelaxations::runOnFunction(BinaryFunction &BF)` scans instruction pairs.
- `MCPlusBuilder` methods include `isADRP`, `getTargetSymbol`, `matchAdrpAddPair`, `getTargetAddend`, and `setOperandToSymbolRef`.
- The sentinel symbol name is `__BOLT_got_zero`.

## Control Flow
The pass runs over functions in parallel. For each non-pseudo `ADRP`, it checks whether the target symbol is `__BOLT_got_zero`. It then examines the next instruction, requires an `ADRP+ADD` match, extracts the `ADD` target symbol, and if the target differs, rewrites operand 1 of the `ADRP` to reference the `ADD` symbol with the same addend and `R_AARCH64_NONE`.

## Dependencies
The implementation depends on AArch64 target matching and symbol-expression creation in `MCPlusBuilder`, `ELF` relocation constants, `BinaryContext`, and `ParallelUtilities`.

## Integration Points
This repair runs after relocation reading and before later AArch64 relaxation/emission stages that need coherent `ADRP` target symbols. It complements `AArch64RelaxationPass`, but addresses a different artifact: wrong `ADRP` symbol references left after relaxation.

## Risks
- The pass only repairs adjacent `ADRP+ADD` pairs in the same basic block.
- It assumes `__BOLT_got_zero` identifies the affected GOT-table placeholder.
- Incorrect pair matching or addend propagation would mis-materialize addresses.
- MC context mutation is guarded by `BC.scopeLock()`, which is needed under parallel execution.

## Test/Build Signals
Tests should cover repaired `ADRP+ADD` pairs, skipped non-placeholder ADRPs, missing next instruction, non-matching pairs, equal symbols, addend preservation, and no-op behavior outside AArch64 relocation mode. Build coverage is through `LLVMBOLTPasses`.
