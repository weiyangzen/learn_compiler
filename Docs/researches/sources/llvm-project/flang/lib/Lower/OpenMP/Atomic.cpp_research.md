# Research: sources/llvm-project/flang/lib/Lower/OpenMP/Atomic.cpp

## Purpose
`Atomic.cpp` lowers parser-analyzed Fortran OpenMP `atomic` constructs into MLIR OpenMP dialect operations. It handles non-capturing read/write/update operations, `atomic capture`, and a supported subset of `atomic compare`, while translating OpenMP hints and memory-order clauses into `omp` dialect attributes.

## Important APIs/Data Structures
- Public entry point: `Fortran::lower::omp::lowerAtomic(AbstractConverter &, SymMap &, SemanticsContext &, pft::Evaluation &, const parser::OpenMPAtomicConstruct &)`.
- It consumes `parser::OpenMPAtomicConstruct::Analysis`, including `atom`, `cond`, `op0`, and `op1`, where `op*.what` encodes read/write/update actions and conditional flags.
- Helper lowering routines include `genAtomicRead`, `genAtomicWrite`, `genAtomicUpdate`, and `genAtomicOperation`.
- It emits `mlir::omp::AtomicReadOp`, `AtomicWriteOp`, `AtomicUpdateOp`, `AtomicCaptureOp`, `AtomicCompareOp`, `omp.yield`, and `omp.terminator`.
- Memory-order helpers translate parser/semantic OpenMP orderings to `mlir::omp::ClauseMemoryOrderKind` and validate them against action kind and OpenMP version.

## Control Flow
`lowerAtomic` builds typed clauses with `makeClauses`, extracts the analyzed atom expression, computes the atom address, hint, and memory order, then branches on whether the analysis has a compare condition. Atomic compare emits an `AtomicCompareOp` region: it lowers the expected value, compares the region argument with that value, lowers the desired value from the write assignment, selects desired or old value, and yields it. For non-compare atomics, it creates an `AtomicCaptureOp` region when `construct.IsCapture()` is true, otherwise directly emits a single operation at the current insertion point. Capture lowering carefully tracks insertion points before, inside, and after the capture so non-atomic operand computation and post-conversion stores are emitted outside the atomic region when needed.

## Dependencies
The file depends on Flang expression analysis and lowering (`Evaluate`, `AbstractConverter`, `StatementContext`, `SymMap`), FIR/HLFIR builder facilities, OpenMP clause conversion from `Clauses.h`, parser analysis data, semantic OpenMP utilities, and MLIR OpenMP/arith/FIR operations. It also reads module-level atomic control settings through FIR helpers when creating `AtomicUpdateOp`.

## Integration Points
`lowerAtomic` is the atomic-specific lowering hook called by higher-level OpenMP lowering. It integrates with `Clauses.cpp` for typed clause creation, with semantic scopes for `requires atomic_default_mem_order`, and with `AbstractConverter` expression overrides to reuse the atomic region argument as the value of the atomic variable while lowering update expressions. It also emits diagnostics/TODOs through MLIR and FIR builder infrastructure.

## Risks
Pointer assignments are explicitly unimplemented. Atomic compare rejects compound `fail`, `capture`, and `weak` clauses. Memory-order validation is subtle because OpenMP versions differ and `requires` memory order can be overridden or decayed depending on action kind. The update path assumes the RHS top-level operation contains the atom and non-atomic operands in a form recognized by `evaluate::GetTopLevelOperationIgnoreResizing`. Capture lowering relies on correct insertion-point management, so adding side-effecting expression lowering could easily place code inside the wrong atomic region.

## Test/Build Signals
Build coverage should compile this file with OpenMP lowering enabled and MLIR OpenMP dialect available. Focused tests should cover `atomic read`, `write`, `update`, `capture`, memory-order clauses, `requires atomic_default_mem_order`, type conversion on read/write, integer/float/complex compare, and current TODO paths for pointer assignment and unsupported compare clauses. The file also has a debug flag, `-fdebug-dump-atomic-analysis`, for inspecting parser atomic analysis.
