# Research: sources/llvm-project/flang/unittests/Optimizer/Builder/Runtime/AssignTest.cpp

## Purpose
This GoogleTest checks generation of the runtime call used for derived-type assignment.

## Important APIs/Data Structures
- `fir::runtime::genAssign()` emits the assignment runtime call.
- `RuntimeCallTest` provides boxed type placeholders and the FIR builder.
- `checkCallOpFromResultBox()` follows uses/conversions from the destination box to the generated `fir.call`.

## Control Flow
The single test creates destination and source undefined boxed values, calls `genAssign()`, and verifies that the destination feeds a call to `_FortranAAssign` with two semantic arguments plus location arguments.

## Dependencies
The file includes `flang/Optimizer/Builder/Runtime/Assign.h`, the shared runtime-call test base, and GoogleTest.

## Integration Points
Derived-type assignment lowering delegates complex copy/finalization behavior to the runtime. This test protects the compiler/runtime symbol and argument-count contract for that delegation.

## Risks
The test does not validate descriptor contents, polymorphism, finalization behavior, or runtime side effects. It only detects generator regressions visible in call creation.

## Test/Build Signals
Part of `FlangOptimizerTests`. Passing means the assignment runtime builder emits `_FortranAAssign` in the expected FIR form.
