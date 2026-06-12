# Research: sources/llvm-project/bolt/tools/llvm-bolt-fuzzer/CMakeLists.txt

## Purpose
This CMake file defines the libFuzzer target for BOLT rewrite input fuzzing.

## Important APIs/data structures
It sets `LLVM_LINK_COMPONENTS` to configured BOLT targets, calls `add_llvm_fuzzer`, disables dylib LLVM linking, and conditionally links `LLVMBOLTRewrite` if the target exists.

## Control flow
CMake declares the fuzzer target from `llvm-bolt-fuzzer.cpp`, then adds rewrite linkage only when fuzzer support creates the target.

## Dependencies
It depends on LLVM fuzzer CMake support, target backends, and BOLT rewrite library.

## Integration points
The file integrates fuzz testing into BOLT's tools tree without forcing fuzzer target availability in all builds.

## Risks
Conditional target existence means some configurations will not build a fuzzer, which is expected but easy to miss in coverage expectations.

## Test/build signals
In fuzzer-enabled builds, the `llvm-bolt-fuzzer` target should compile and link against `LLVMBOLTRewrite`.
