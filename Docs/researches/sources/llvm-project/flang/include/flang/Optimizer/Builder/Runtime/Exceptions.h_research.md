# Research: sources/llvm-project/flang/include/flang/Optimizer/Builder/Runtime/Exceptions.h

## Purpose
`Runtime/Exceptions.h` declares builder helpers for IEEE floating-point exception and mode support. It bridges Fortran IEEE flag/mode concepts to runtime and platform fenv operations.

## Important APIs/Data Structures
APIs include `genMapExcept`, `genFeclearexcept`, `genFeraiseexcept`, `genFetestexcept`, `genFedisableexcept`, `genFeenableexcept`, `genFegetexcept`, `genSupportHalting`, `genGetUnderflowMode`, `genSetUnderflowMode`, `genGetModesTypeSize`, and `genGetStatusTypeSize`. They consume MLIR values for exception masks or mode bits and return MLIR values where the runtime produces a result.

## Control Flow
IEEE intrinsic lowering maps Fortran exception sets to fenv masks, emits clear/raise/test/enable/disable/get operations, and queries or sets underflow and halting modes. Size query helpers allow lowering to allocate or handle mode/status storage using runtime-defined sizes.

## Dependencies
The header includes `mlir/IR/Value.h` and forward declares `mlir::Location` and `fir::FirOpBuilder`. It likely pairs with `LowLevelIntrinsics.h` for fenv declarations in implementation.

## Integration Points
These helpers are used by IEEE intrinsic lowering in `IntrinsicCall.h`, especially `IEEE_GET_FLAG`, `IEEE_SET_FLAG`, halting mode support, underflow mode, and modes/status routines.

## Risks
Floating-point environment support is platform-sensitive. Exception masks must be mapped correctly from Fortran IEEE values to C fenv values. Enabling/disabling halting may not be supported everywhere, so lowering must honor runtime support queries.

## Test/Build Signals
Signals include lowering tests for IEEE exception intrinsics and runtime tests on platforms with fenv support. Cross-platform build bots are important because fenv APIs and exception behavior vary.
