# Research: sources/llvm-project/clang-tools-extra/clangd/fuzzer/FuzzerClangdMain.cpp

## Purpose
`FuzzerClangdMain.cpp` provides a standalone entry point for the clangd fuzzer when not linking against libFuzzer. It lets developers sanity-check fuzz inputs using LLVM's fuzzer CLI helper.

## Important APIs/data structures
The file declares external `LLVMFuzzerTestOneInput(const uint8_t *Data, size_t Size)` and implements `main` by calling `llvm::runFuzzerOnInputs(argc, argv, LLVMFuzzerTestOneInput)`.

## Control flow
Program startup forwards command-line arguments and the fuzz callback to LLVM's input runner. The runner reads specified inputs and invokes `LLVMFuzzerTestOneInput` for each.

## Dependencies
It depends on `llvm/FuzzMutate/FuzzerCLI.h` and the fuzz target implementation provided by `clangd-fuzzer.cpp`.

## Integration points
The CMake fuzzer target uses this file as `DUMMY_MAIN`, enabling non-libFuzzer builds of `clangd-fuzzer`.

## Risks
The callback signature in this file uses `const uint8_t *`, while the implementation file exposes the conventional fuzzer entry point. Signature mismatches would surface at link or compile time depending on declarations. This main is only for standalone input replay, not coverage-guided fuzzing itself.

## Test/build signals
Successful linking with `clangd-fuzzer.cpp` confirms the callback is available. Running the binary against seed corpus files validates the replay path.
