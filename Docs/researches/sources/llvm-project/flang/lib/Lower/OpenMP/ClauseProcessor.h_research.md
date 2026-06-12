# Research: sources/llvm-project/flang/lib/Lower/OpenMP/ClauseProcessor.h

## Purpose
`ClauseProcessor.h` declares the main helper class used by Flang OpenMP lowering to process typed clauses. It defines the clause-processing surface that construct lowering calls to populate MLIR OpenMP operation operand structs.

## Important APIs/Data Structures
- `ClauseProcessor` stores an `AbstractConverter`, `SemanticsContext`, and local copy of `List<Clause>`.
- `DefaultMapsTy` maps `Defaultmap::VariableCategory` to `Defaultmap::ImplicitBehavior` for target default-map handling.
- The class exposes many `process*` methods grouped conceptually as unique clauses and repeatable clauses.
- Private helpers include typed `findUniqueClause`, `findRepeatableClause`, `markClauseOccurrence`, and `processMapObjects`.
- `processTODO<Ts...>` reports unimplemented clauses for a specific directive while respecting OpenMP SIMD-only mode behavior.

## Control Flow
The header itself contains template implementations for `processTODO`, `findUniqueClause`, and `findRepeatableClause`. `processTODO` iterates through stored clauses and checks whether each clause payload matches any template type. Finder wrappers delegate to `ClauseFinder`, letting the `.cpp` implementations operate on typed payload pointers and callbacks.

## Dependencies
The header includes `ClauseFinder.h`, `Utils.h`, `AbstractConverter`, bridge/directive support, clause definitions, reduction support, FIR TODO helpers, parser source blocks, and MLIR OpenMP dialect declarations. These dependencies reflect the broad role of clause processing across expression lowering, map handling, reductions, and diagnostics.

## Integration Points
OpenMP construct lowering creates a `ClauseProcessor` after parser clauses have been converted by `makeClauses`. It then calls only the `process*` methods relevant to the operation being built. The operand structs passed to these methods are MLIR OpenMP dialect integration points, while object vectors returned by map/reduction/device-pointer processors are used later for block arguments, privatization, or target capture behavior.

## Risks
The interface is large and couples clause lowering to many MLIR operand struct names. Adding or changing an OpenMP clause requires coordinated updates in clause representation, processor declaration, implementation, and construct callers. Because `clauses` is copied into the processor, code should avoid assuming external mutation after construction. `processTODO` depends on the caller passing the right directive and unhandled clause types.

## Test/Build Signals
Compile failures in this header usually indicate MLIR operand struct API changes, missing clause type declarations, or mismatched `.cpp` implementations. Functional tests are indirect through construct lowering tests that verify each `process*` method contributes the expected MLIR operands and diagnostics.
