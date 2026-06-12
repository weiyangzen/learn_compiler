# Research: sources/linux/tools/testing/radix-tree/regression.h

## Purpose
Declares the four radix-tree regression test entry points shared by regression-specific source files and suite drivers.

## Important APIs/Data Structures
Exports `regression1_test()`, `regression2_test()`, `regression3_test()`, and `regression4_test()` behind include guard `__REGRESSION_H__`.

## Control Flow
There is no runtime control flow; this header supplies declarations so independent regression implementations can be linked into a common test program.

## Dependencies
Depends only on C linkage and the regression implementation files.

## Integration Points
Integrated by individual regression `.c` files and any higher-level radix-tree test runner that invokes the regression functions.

## Risks
The header must stay synchronized with implemented regression functions. It intentionally contains no state or inline behavior.

## Test/Build Signals
Compilation will fail if a declared regression function is missing at link time or if the include guard is broken.
