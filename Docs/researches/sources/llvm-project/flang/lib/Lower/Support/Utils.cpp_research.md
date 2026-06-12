# Research: sources/llvm-project/flang/lib/Lower/Support/Utils.cpp

## Purpose

This file provides lower-level support utilities used by Flang lowering. Its two main jobs are structural hashing/equality for `Fortran::evaluate` expression trees and helper logic for privatizing symbols for OpenMP private clauses and FIR `do concurrent` locality specifiers. The expression utilities let AST-like front-end values be used safely as DenseMap keys even though copied expressions do not have stable object identity. The privatization utilities build MLIR/FIR privatizer operations, initialize private storage, and optionally emit firstprivate copy regions.

## Important APIs/Data Structures

- `HashEvaluateExpr` recursively hashes `Fortran::evaluate` expression variants, `DataRef`, `ArrayRef`, `Component`, `ProcedureRef`, constants, constructors, and related front-end nodes.
- `IsEqualEvaluateExpr` mirrors the hash walker with structural equality over the same front-end expression family.
- Free `getHashValue` overloads expose hashing for `SomeExpr *`, `ExplicitIterSpace::ArrayBases`, and `evaluate::Component *`.
- Free `isEqual` overloads implement DenseMap-compatible equality, including special handling for DenseMap empty/tombstone keys and true identity for `semantics::Symbol *`.
- `copyFirstPrivateSymbol` delegates firstprivate/local-init copy work to `AbstractConverter::copyHostAssociateVar`.
- `privatizeSymbol<OpType, OperandsStructType>` is instantiated for `mlir::omp::PrivateClauseOp` and `fir::LocalitySpecifierOp`.

## Control Flow

Expression hashing and equality are entirely recursive visitors over front-end expression variants. Public overloads unwrap pointer-key cases, handle DenseMap sentinel keys, and then either compare pointer identity or fall back to structural comparison.

Privatization starts by selecting the effective symbol, with a special ultimate-symbol rule for `do concurrent`. It ensures module variables are instantiated when needed, looks up the host `SymbolBox`, derives the allocation type, boxes arrays, and creates stack storage for boxed values when a nested region needs a reference. It then either reuses an existing privatizer symbol or inserts a new one at module scope. The new privatizer may receive an init region, a cleanup region via `populateByRefInitAndCleanupRegions`, and a copy region for firstprivate/local-init semantics. At the end, clause operand structures are populated and `do concurrent` privatized symbols are recorded.

## Dependencies

The file depends on Flang lowering infrastructure (`AbstractConverter`, `ConvertVariable`, `IterationSpace`, `PFTBuilder`, private reduction utilities), HLFIR/FIR builder support, semantic symbol helpers, OpenMP dialect operations, LLVM DenseMap conventions, and common/evaluate variant visitors.

## Integration Points

The DenseMap helpers are consumed through ADL by lowering containers that key on expression pointers and array bases. `privatizeSymbol` integrates with OpenMP lowering by producing `omp.private` clause metadata and with FIR `do concurrent` lowering by producing `fir.locality_specifier` operations. It also interacts with symbol mapping, host association copying, variable instantiation, HLFIR boxing, and default initialization logic.

## Risks

Several hash implementations are intentionally incomplete for constants, array constructors, and structure constructors, which can increase collisions and make equality performance important. The equality walker must remain aligned with the hash walker; adding a new evaluate node in one but not the other can break DenseMap behavior. Privatization has semantic edge cases around polymorphic values, parent components, array boxing, firstprivate on SIMD, and module variables first seen inside nested scopes. The TODO paths for polymorphic copy and related allocation cases are correctness boundaries.

## Test/Build Signals

Relevant signals are Flang lowering and OpenMP/do-concurrent tests that exercise private, firstprivate, locality local/local_init, host association, module-use variables, default-initialized derived types, boxed arrays, and expression-keyed lowering caches. Build coverage comes from compiling `flang/lib/Lower` and from template instantiations for the two privatizer operation families.
