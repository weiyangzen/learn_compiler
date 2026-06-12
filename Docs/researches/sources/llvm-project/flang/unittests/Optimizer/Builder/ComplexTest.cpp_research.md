# Research: sources/llvm-project/flang/unittests/Optimizer/Builder/ComplexTest.cpp

## Purpose
This GoogleTest file checks FIR complex-number builder utilities, especially type selection and semantic conversions between complex kinds.

## Important APIs/Data Structures
- `flang/Optimizer/Builder/Complex.h` provides complex builder helpers.
- `fir::FirOpBuilder` constructs MLIR/FIR operations.
- `mlir::ComplexType` and floating-point element types represent complex values.
- The `ComplexTest` fixture initializes FIR dialects, a module, and a builder insertion point.

## Control Flow
The fixture sets up an MLIR context and function body. `verifyTypes` checks that helper-created complex operations have expected complex element types. `verifyConvertWithSemantics` verifies conversions preserve Fortran semantics when changing complex kinds, including the generated operations and resulting types.

## Dependencies
The file includes Complex builder, FIRBuilder, KindMapping, InitFIR, and GoogleTest. It depends on MLIR complex type support and FIR dialect registration.

## Integration Points
Complex builder helpers are used during lowering of Fortran complex expressions and conversions. They connect semantic type/kind information to FIR/MLIR operation construction.

## Risks
Complex conversion semantics can differ from simple MLIR casts when precision and component extraction/insertion are involved. The test may need adjustment if FIR changes how complex constants or conversions are represented.

## Test/Build Signals
Built into `FlangOptimizerTests`. Passing confirms complex helper type construction and conversion behavior for the covered cases.
