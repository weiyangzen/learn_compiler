# Research: sources/llvm-project/flang/tools/tco/tco.cpp

## Purpose
Implements `tco`, a tool that consumes FIR/MLIR and runs lowering/codegen pipelines toward LLVM dialect or final MLIR/LLVM output.

## Important APIs/Data Structures
Important options include input/output file, `emit-fir`, optimization level, target triple/CPU/features, codegen LLVM/final MLIR toggles, alias-analysis enablement, test-generator mode, and FP max/min behavior. Key functions include `printModule`, optimization-level parsing, pass-pipeline execution, and `main`.

## Control Flow
The tool initializes LLVM/MLIR/FIR, parses an input MLIR module, configures target and kind mapping attributes, builds a pass manager, adds FIR transformation/codegen pipelines according to options, runs passes, and writes the resulting module/output file.

## Dependencies
Depends on FIR codegen/dialect/support/transforms, Flang pass pipelines, FP max/min parsing, cross-tool target helpers, MLIR parser/pass infrastructure, and LLVM target/output utilities.

## Integration Points
Integrated as a test/developer lowering tool and listed as a `check-flang` dependency. It exercises the FIR-to-LLVM path separately from the full source frontend.

## Risks
Risks include pass ordering mistakes, invalid target/kind mapping attributes, option mismatch with `bbc`/`flang`, and final-output mode confusion.

## Test/Build Signals
Build signal is the `tco` target linking with FIR codegen and MLIR translation libraries. Test signal is lit coverage that pipes FIR/MLIR through `tco` and checks emitted IR.
