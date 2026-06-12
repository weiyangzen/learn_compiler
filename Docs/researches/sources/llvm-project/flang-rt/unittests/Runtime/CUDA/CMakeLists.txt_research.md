# Research: sources/llvm-project/flang-rt/unittests/Runtime/CUDA/CMakeLists.txt

## Purpose
Builds the CUDA Fortran runtime GoogleTest binary when CUF runtime tests are enabled.

## Important APIs/data structures
Calls `add_flangrt_unittest(FlangCufRuntimeTests ...)` with CUDA test sources `Allocatable.cpp`, `AllocatorCUF.cpp`, `DefaultStream.cpp`, and `Memory.cpp`, then links `flang_rt.cuda.default`.

## Control flow
When the parent runtime CMake file enters this directory, CMake creates a `FlangCufRuntimeTests` executable and attaches the default CUDA runtime support library. Offload-specific target properties are applied by the helper in the parent unit-test CMake file.

## Dependencies
Depends on parent helper functions, GoogleTest infrastructure, CUDA language/runtime availability, and target `flang_rt.cuda.default`.

## Integration points
Connected to the main runtime CMake through `FLANG_RT_INCLUDE_CUF`. The resulting binary is discovered by the gtest lit configuration.

## Risks
The test target is only valid when CUDA support libraries and headers are configured. Missing device-symbol resolution properties would affect offload builds.

## Test/build signals
Successful build produces `FlangCufRuntimeTests` with individual CUDA runtime gtests discoverable by lit.
