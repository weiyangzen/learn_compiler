# Research: sources/llvm-project/flang/include/flang/Optimizer/Builder/Runtime/EnvironmentDefaults.h

## Purpose
`Runtime/EnvironmentDefaults.h` declares support for embedding compile-time default environment variables into generated code so the Fortran runtime can apply them during startup if the environment does not already define them.

## Important APIs/Data Structures
The main API is `genEnvironmentDefaults`, which takes a `FirOpBuilder`, location, and `std::vector<Fortran::lower::EnvironmentDefault>`, and returns an MLIR value representing the generated default list. The header forward declares `fir::GlobalOp`, though the public function returns only `mlir::Value`.

## Control Flow
Driver/lowering code collects command-line-derived environment defaults, calls `genEnvironmentDefaults`, and passes the resulting list into runtime startup generation. The generated data layout is defined by the runtime environment-default-list contract.

## Dependencies
The header uses `<vector>` and forward declarations for FIR builder/global, MLIR location/value, and `Fortran::lower::EnvironmentDefault`. The comments reference the runtime header `environment-default-list.h`.

## Integration Points
It integrates compiler options such as environment-controlled runtime behavior with `Runtime/Main.h` startup generation. It avoids option-specific runtime calls by using a generic defaults list.

## Risks
The generated list must match the runtime ABI exactly. Incorrect string storage, terminators, or ordering can make startup defaults ineffective or unsafe. Changes to `EnvironmentDefault` or the runtime list layout require coordinated updates.

## Test/Build Signals
Tests should inspect generated globals/values for compile-time environment defaults and verify `genMain` receives them. Runtime tests should confirm defaults are applied only when variables are absent from the actual environment.
