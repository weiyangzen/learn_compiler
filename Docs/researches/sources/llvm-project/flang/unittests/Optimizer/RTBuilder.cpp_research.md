# Research: sources/llvm-project/flang/unittests/Optimizer/RTBuilder.cpp

## Purpose
This unit test checks that Flang runtime type modeling distinguishes C99 complex runtime signatures from C++ `std::complex` signatures.

## Important APIs/Data Structures
It declares a fake runtime function `c99_cacosf(c_float_complex_t)` and uses `fir::runtime::RuntimeTableKey<decltype(c99_cacosf)>::getTypeModel()` to obtain the modeled MLIR function type.

## Control Flow
The test registers and loads FIR dialects into an MLIR context, materializes the runtime signature, casts it to `mlir::FunctionType`, and checks that it has one complex-f32 input and one complex-f32 result.

## Dependencies
It depends on `flang/Optimizer/Builder/Runtime/RTBuilder.h`, `flang/Optimizer/Support/InitFIR.h`, MLIR context/type APIs, gtest, and C++ complex support.

## Integration Points
The test protects the runtime builder contract used by FIR lowering when generating calls to runtime functions whose ABI-visible complex spelling matters.

## Risks
C99 complex and C++ complex may be layout-compatible but not link-compatible on some ABIs, so collapsing them to the same host C++ type would produce wrong runtime call signatures.

## Test/Build Signals
A passing test indicates that FIR runtime table introspection emits the intended MLIR complex type for C99 complex runtime APIs.
