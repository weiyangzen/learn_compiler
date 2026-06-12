# Research: sources/llvm-project/flang/include/flang/Optimizer/Builder/Runtime/Main.h

## Purpose
`Runtime/Main.h` declares `genMain`, the builder helper responsible for emitting Fortran runtime startup entry code. It incorporates environment defaults and optional initialization for CUDA and coarray environments.

## Important APIs/Data Structures
The sole API is `genMain(fir::FirOpBuilder &, mlir::Location, const std::vector<Fortran::lower::EnvironmentDefault> &, bool initCuda = false, bool initCoarrayEnv = false)`. It consumes compile-time environment defaults and two feature flags.

## Control Flow
Program lowering calls `genMain` around main-program generation. The implementation is expected to emit runtime initialization, pass environment defaults, and conditionally initialize CUDA or coarray runtime state before user program execution.

## Dependencies
The header includes `flang/Lower/EnvironmentDefault.h` and `<vector>`, and forward declares MLIR location plus FIR builder/global types. It ties to `EnvironmentDefaults.h` conceptually.

## Integration Points
This is the startup integration point between lowering, runtime environment defaults, CUDA initialization, coarray initialization, and generated main program structure.

## Risks
Startup code ordering matters. Missing environment defaults or feature initialization can produce runtime behavior differences before user code runs. CUDA/coarray flags must match compilation options and linked runtime support.

## Test/Build Signals
Tests should inspect generated main/startup IR for normal programs, programs with environment defaults, CUDA initialization, and coarray initialization. Link tests are useful because startup routines must match runtime symbols.
