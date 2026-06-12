# Research: sources/llvm-project/flang/tools/bbc/bbc.cpp

## Purpose
Implements the `bbc` tool, a developer/compiler driver that parses Fortran, runs semantic analysis, lowers to FIR/HLFIR/MLIR, optionally runs OpenMP and optimization pipelines, and emits MLIR or LLVM-related output.

## Important APIs/Data Structures
Important command-line data includes input/output paths, module include/search options, language feature flags, OpenMP/OpenACC/CUDA switches, target triple/CPU/features, default-kind options, optimization level, and FP max/min behavior. Key functions include `registerAllPasses`, target-machine setup, `runOpenMPPasses`, `convertFortranSourceToMLIR`, and `main`.

## Control Flow
`main` initializes LLVM/MLIR, parses options, sets language/default-kind/lowering options, then either parses existing MLIR or parses Fortran source. Source conversion builds parsing state, runs semantics, creates PFT, lowers through the bridge to MLIR, verifies, optionally runs pass pipelines, and prints or writes output.

## Dependencies
Depends on Flang frontend/lowering/parser/semantics/evaluate/support libraries, FIR/HLFIR/MIF/CUF dialects and transforms, MLIR pass/parser infrastructure, LLVM target/command-line/output utilities, and OpenMP dialect support.

## Integration Points
Integrated as a Flang developer tool and as a test dependency in `test/CMakeLists.txt`. It exercises much of the frontend-to-FIR stack and feeds MLIR/FIR tests.

## Risks
Risks include option drift from the main `flang` driver, target configuration mismatches, pass pipeline ordering bugs, OpenMP/OpenACC flag interactions, and diagnostics diverging from production frontend paths.

## Test/Build Signals
Build signal is the `bbc` target linking all frontend/lowering dependencies. Test signal comes from `check-flang` tests invoking `bbc`, plus smoke tests that parse/lower Fortran and verify emitted FIR.
