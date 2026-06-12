# Research: sources/llvm-project/flang/include/flang/Optimizer/Dialect/FIROperationMoveOpInterface.h

## Purpose

`FIROperationMoveOpInterface.h` declares generated C++ support and helper functions for operations that control movement of nested operations during transformations.

## Important APIs and Data Structures

It declares `fir::detail::verifyOperationMoveOpInterface`, includes generated `FIROperationMoveOpInterface.h.inc`, and declares free helpers `canMoveFromDescendant` and `canMoveOutOf`.

## Control Flow

Transformations query the free helpers or generated interface methods to decide whether a candidate operation can be moved into or out of a region-owning operation. Interface verification checks invariants on implementing operations.

## Dependencies

Dependencies include MLIR op definition and operation headers, LLVM logical result support, and the generated interface include.

## Integration Points

CUF kernel operations implement this interface. Loop-like or region operations can use it to restrict hoisting or sinking even for otherwise pure/speculatable operations.

## Risks

Incorrect movement permissions can break region semantics, especially for accelerator kernels or operations with capture boundaries. Helper behavior must handle `nullptr` candidates consistently with the interface contract.

## Test/Build Signals

Build signals include generated interface availability and verifier linkage. Test signals include transformation tests that respect movement restrictions and verifier tests for implementing operations.
