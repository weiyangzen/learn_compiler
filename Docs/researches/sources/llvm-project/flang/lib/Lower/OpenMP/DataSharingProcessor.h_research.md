# Research: sources/llvm-project/flang/lib/Lower/OpenMP/DataSharingProcessor.h

## Purpose
`DataSharingProcessor.h` declares Flang's OpenMP data-sharing processor. It defines the state and API for collecting symbols that need privatization and for splitting privatization work into pre-operation and post-operation phases.

## Important APIs/Data Structures
- `DataSharingProcessor` owns clause data, PFT evaluation context, symbol sets, delayed/eager mode flags, target-privatization mode, and a reference to the active `SymMap`.
- `OMPConstructSymbolVisitor` records which OpenMP or declaration construct defines each symbol.
- Public methods include two constructors, `processStep1`, `processStep2`, `pushLoopIV`, `getAllSymbolsToPrivatize`, `getDelayedPrivSymbols`, and `privatizeSymbol`.
- Private methods cover symbol collection, barrier insertion, firstprivate/lastprivate copies, clone/deallocation helpers, and OpenMP privatizing-construct classification.

## Control Flow
The header documents the two-step privatization protocol. Step 1 clones private variables and performs firstprivate copies at the point where bounds or construct operands may need privatized symbols. Step 2 requires the completed MLIR operation so lastprivate copy-out and cleanup/deallocation can be inserted in the correct location.

## Dependencies
The header depends on `AbstractConverter`, `OpenMP.h`, typed `Clauses.h`, FIR builder APIs, parser parse-tree types, semantic symbols, and MLIR OpenMP dialect private-clause operand declarations.

## Integration Points
Construct lowering instantiates `DataSharingProcessor` with the current converter, semantics context, clause list, evaluation, and symbol map. Loop lowering additionally calls `pushLoopIV` so lastprivate copy-out can update source loop variables. Delayed privatization users pass `mlir::omp::PrivateClauseOps` to receive private-clause operation data.

## Risks
The processor stores many mutable sets and insertion points, so callers must follow the intended Step 1/Step 2 order. The constructor parameters distinguish ordinary and target privatization; incorrect `isTargetPrivatization` use can duplicate or omit captures in combined target constructs. Since the visitor uses parser walk state, any parser tree shape changes can affect symbol ownership classification.

## Test/Build Signals
Header build failures would indicate API drift in OpenMP dialect private-clause structs, parser types, or semantic symbols. Functional test signals come from lowering tests that compare eager and delayed privatization, nested scopes, loop lastprivate behavior, and target combined constructs.
