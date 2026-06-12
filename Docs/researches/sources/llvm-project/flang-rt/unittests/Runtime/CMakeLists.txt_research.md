# Research: sources/llvm-project/flang-rt/unittests/Runtime/CMakeLists.txt

## Purpose
Defines the main flang-rt GoogleTest runtime test binary and optional CUDA runtime test subdirectory.

## Important APIs/data structures
Calls `add_flangrt_unittest(RuntimeTests ...)` with many runtime test source files and links `flang_rt.runtime.unittest`. Adds compile definition `NOT_EXE` pointing at LLVM's `not` tool. Conditionally calls `add_subdirectory(CUDA)` when `FLANG_RT_INCLUDE_CUF` is enabled.

## Control flow
CMake aggregates all listed runtime C++ tests into one `RuntimeTests` executable, links the runtime unittest library, sets a helper path macro, and then includes CUDA tests only for CUF-enabled builds.

## Dependencies
Depends on the helper from parent `unittests/CMakeLists.txt`, GoogleTest infrastructure, `flang_rt.runtime.unittest`, `LLVM_TOOLS_DIR`, and optional CUF configuration.

## Integration points
This is the central build list for host runtime gtests. Listed files such as allocation, descriptors, I/O, formatting, and intrinsic tests are discovered by the Unit lit config through the resulting binary.

## Risks
Adding a source here changes the single `RuntimeTests` binary's link dependencies and death-test environment. Optional CUDA tests are separate and gated to avoid requiring CUDA in normal builds.

## Test/build signals
Successful build produces `RuntimeTests`; lit should discover its individual GoogleTest cases under the flang-rt Unit suite.
