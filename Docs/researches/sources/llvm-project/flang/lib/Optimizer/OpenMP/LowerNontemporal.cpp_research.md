# Research: sources/llvm-project/flang/lib/Optimizer/OpenMP/LowerNontemporal.cpp

## Purpose
This pass lowers OpenMP SIMD `nontemporal` clauses by marking corresponding FIR load and store operations as nontemporal. It propagates from the clause variables through common FIR addressing operations to the base operand.

## Important APIs and Data Structures
- `LowerNontemporalPass` derives from generated `LowerNontemporalPassBase`.
- `addNonTemporalAttr(omp::SimdOp)` handles one SIMD operation.
- A local `getBaseOperand` lambda strips `fir.array_coor`, `fir::cg::XArrayCoorOp`, `fir.load`, and `fir.box_addr` chains.
- The pass mutates `fir::LoadOp::setNontemporal(true)` and `fir::StoreOp::setNontemporal(true)`.

## Control Flow
The pass walks all `omp.simd` operations. For each SIMD op with nontemporal variables, it walks nested operations, checks every FIR load/store, skips allocatable and pointer types, traces the accessed memref to a base operand, and if that base operand appears in `simdOp.getNontemporalVars()`, sets the nontemporal flag on the load or store.

## Dependencies
The file depends on FIR codegen array-coordinate ops, FIR operation support, OpenMP pass declarations, OpenMP dialect ops, and LLVM `TypeSwitch`.

## Integration Points
It prepares FIR memory operations for later FIR-to-LLVM lowering so nontemporal memory hints can become lower-level memory attributes or metadata. It consumes variables carried by the OpenMP SIMD operation.

## Risks
The base-operand tracing only handles a fixed set of FIR addressing operations. The TODO notes that nontemporal inside atomic constructs is not handled. Allocatable and pointer types are skipped to avoid box-related ambiguity, which may miss valid cases. Alias or partial-overlap concerns are not analyzed here; matching is syntactic against clause variables.

## Test and Build Signals
The pass builds in `FlangOpenMPTransforms`. Tests should cover loads and stores through array coordinates, extended array coordinates, load/box_addr chains, skipped pointer and allocatable cases, SIMD ops without nontemporal vars, and ensuring unrelated memory operations are not marked.
