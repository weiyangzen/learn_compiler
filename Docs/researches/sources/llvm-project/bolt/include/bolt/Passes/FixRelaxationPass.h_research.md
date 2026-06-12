# Research: sources/llvm-project/bolt/include/bolt/Passes/FixRelaxationPass.h

## Purpose
Declares a pass for repairing instructions whose targets became wrong because linker relaxation changed instruction forms without properly updating relocation types. It is a cleanup pass for binaries whose relaxed instruction metadata is inconsistent.

## Important APIs/Data Structures
`FixRelaxations` derives from `BinaryFunctionPass`, exposes `getName()` as `fix-relaxations`, declares `runOnFunctions(BinaryContext &)`, and delegates to private `runOnFunction(BinaryFunction &)`. The header stores no extra analysis state.

## Control Flow
The pass entry point iterates functions and checks individual instructions for target/relocation inconsistencies. Per-function processing fixes target operands before later passes rely on CFG and relocation fidelity.

## Dependencies
Depends on `BinaryPasses.h` and target-specific instruction/relocation helpers available through `BinaryContext` and `MCPlusBuilder` in the implementation.

## Integration Points
Feeds the disassembly, CFG construction, branch relaxation, and emission stages by normalizing relaxed instruction targets. It is especially relevant before transformations that assume branch and call targets match relocation records.

## Risks
Relaxation repairs are architecture-sensitive and can be ambiguous if relocation metadata is already lost. A wrong repair can silently redirect control flow, while a missed repair can break later CFG validation or emission.

## Test/Build Signals
Expected signals are fixed target operands in disassembly dumps, no unexpected relocation/branch-target assertions downstream, and correct control-flow reconstruction for binaries produced by linkers with relaxation quirks.
