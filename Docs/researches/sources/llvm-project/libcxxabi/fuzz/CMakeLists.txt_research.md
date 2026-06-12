# Research: sources/llvm-project/libcxxabi/fuzz/CMakeLists.txt

## Purpose
Defines the libc++abi demangler fuzz target when sanitizer coverage fuzzing is enabled.

## Important APIs/Data Structures
Adds executable `cxa_demangle_fuzzer` from `cxa_demangle_fuzzer.cpp` and `../src/cxa_demangle.cpp`, then links `LLVMFuzzer`.

## Control Flow
The target is only created inside `if(LLVM_USE_SANITIZE_COVERAGE)`. Otherwise this directory contributes no target.

## Dependencies
Depends on LLVM's libFuzzer integration and the demangler implementation source.

## Integration Points
Added from top-level libcxxabi only when tests are included. It exercises the exported demangle API through direct source linkage.

## Risks
The fuzzer compiles a local copy of `cxa_demangle.cpp`, so it may miss interactions with the full runtime link environment. It is disabled unless sanitizer coverage is explicitly configured.

## Test/Build Signals
Presence of the `cxa_demangle_fuzzer` target indicates fuzzing support. Link failures usually indicate missing `LLVMFuzzer` or sanitizer coverage setup.
