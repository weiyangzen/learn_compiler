# Research: sources/llvm-project/flang/tools/fir-opt/fir-opt.cpp

## Purpose
Implements the `fir-opt` optimizer driver, registering FIR/HLFIR/OpenACC/OpenMP/codegen passes and delegating command-line pass execution to MLIR's opt main.

## Important APIs/Data Structures
Key API is `main`; it registers FIR passes, HLFIR passes, OpenACC/OpenMP passes, lowering/codegen pipelines, and optional test passes such as FIR alias analysis and OpenACC interface tests.

## Control Flow
`main` initializes Flang dialects/passes, conditionally registers test passes, then calls `MlirOptMain` with a registry that can parse FIR/HLFIR/CUF/MIF/OpenMP MLIR and run requested passes.

## Dependencies
Depends on MLIR opt tooling, Flang optimizer pass headers, FIR initialization, and optional test-pass declarations compiled when tests are included.

## Integration Points
Integrated as the main FIR/HLFIR MLIR test driver. Many lit tests call `fir-opt` with specific pass pipelines and FileCheck the transformed IR.

## Risks
Risks include missing pass registration, dialect registration ordering issues, and test-only passes accidentally unavailable when `FLANG_INCLUDE_TESTS` is expected.

## Test/Build Signals
Build signal is `fir-opt` linking with dialect and transform libraries. Test signal is broad `check-flang` FIR/HLFIR/OpenMP/OpenACC pass coverage.
