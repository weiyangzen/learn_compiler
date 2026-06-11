# Research: sources/llvm-project/clang/tools/clang-fuzzer/DummyClangFuzzer.cpp

Source group: `group-006098-6c48b4e3bcd9`
Grouped report: `Docs/researches/groups/group-006098-6c48b4e3bcd9_research.md`

## `sources/llvm-project/clang/tools/clang-fuzzer/DummyClangFuzzer.cpp`
Purpose: provides a normal `main()` so fuzz targets can run without linking libFuzzer. Important symbols/config: forwards to `llvm::runFuzzerOnInputs`, using externally defined `LLVMFuzzerTestOneInput` and `LLVMFuzzerInitialize`. Dependencies/integration: selected by CMake when no fuzzing engine is linked. Risks/study notes: this is a harness adapter only; correctness depends on compatible signatures in the target translation units.
