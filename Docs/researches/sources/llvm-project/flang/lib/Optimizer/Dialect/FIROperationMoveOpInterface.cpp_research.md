# Research: sources/llvm-project/flang/lib/Optimizer/Dialect/FIROperationMoveOpInterface.cpp

## Purpose
This file implements support for FIR's operation movement interface. It provides verification and default helper functions used by transformations that want to move operations across region boundaries.

## Important APIs/Data Structures
The key APIs are `fir::detail::verifyOperationMoveOpInterface`, `fir::canMoveFromDescendant`, and `fir::canMoveOutOf`. The generated interface implementation is included from `FIROperationMoveOpInterface.cpp.inc`.

## Control Flow
Verification rejects use of the interface on operations with no regions. `canMoveFromDescendant` asserts ancestor relationships, then dispatches to `OperationMoveOpInterface` if implemented; otherwise it permits movement. `canMoveOutOf` similarly validates ancestry and delegates or defaults to true.

## Dependencies
The file depends on the public FIR operation move interface header and the generated interface implementation include.

## Integration Points
Region-owning operations such as CUF kernel ops can implement this interface to constrain LICM or other motion passes. The generic helper functions let transformations ask the operation hierarchy whether a candidate operation may be moved.

## Risks
The default behavior permits movement when no interface is implemented, so operations with special region semantics must opt in. The helpers use assertions for ancestry assumptions; callers must pass correctly related operations in non-assert builds as well.

## Test/Build Signals
Tests should verify interface rejection on regionless ops, default permissive behavior, and custom restrictions from implementing operations such as `cuf.kernel`. Build signals include successful generation of the interface `.cpp.inc`.
