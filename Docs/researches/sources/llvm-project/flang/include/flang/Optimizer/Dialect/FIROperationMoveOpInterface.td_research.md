# Research: sources/llvm-project/flang/include/flang/Optimizer/Dialect/FIROperationMoveOpInterface.td

## Purpose

`FIROperationMoveOpInterface.td` defines a MLIR operation interface that lets operations control whether transformations may move operations across their region boundaries.

## Important APIs and Data Structures

It defines `OperationMoveOpInterface` in namespace `::fir` with verifier `detail::verifyOperationMoveOpInterface`. Methods are `canMoveFromDescendant(Operation *descendant, Operation *candidate)` and `canMoveOutOf(Operation *candidate)`.

## Control Flow

TableGen generates interface declarations and definitions. Transformations call interface methods before moving operations from descendants into an operation or out of an operation. A `nullptr` candidate asks about movement in general.

## Dependencies

It includes MLIR `Interfaces.td` and relies on helper verification declared in the C++ header.

## Integration Points

The interface is used by operations such as `cuf.kernel` that combine region semantics with movement restrictions. It complements MLIR's loop-like and side-effect interfaces.

## Risks

The interface can only protect semantics if transformations query it. Implementations must be conservative for unknown descendants or candidates. Verifier logic should ensure operations do not expose inconsistent movement policies.

## Test/Build Signals

Build signals include generated interface headers/definitions via CMake. Test signals include TableGen generation, verifier tests, and optimization tests proving operations are not hoisted or sunk across prohibited boundaries.
