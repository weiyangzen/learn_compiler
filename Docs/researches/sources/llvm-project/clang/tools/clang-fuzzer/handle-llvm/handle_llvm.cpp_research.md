# Research: sources/llvm-project/clang/tools/clang-fuzzer/handle-llvm/handle_llvm.cpp

Source group: `group-006098-6c48b4e3bcd9`
Grouped report: `Docs/researches/groups/group-006098-6c48b4e3bcd9_research.md`

## `sources/llvm-project/clang/tools/clang-fuzzer/handle-llvm/handle_llvm.cpp`
Purpose: parses generated LLVM IR, optimizes it, JIT-runs optimized and unoptimized versions, and compares resulting array mutations to detect miscompiles. Important symbols/config: `getOptLevel`, `RunOptimizationPasses`, `OptLLVM`, `CreateAndRunJITFunc`, `RunFuncOnInputs`, and `HandleLLVM`; assumes an entry function `foo(int*, int*, int*, int)`. Dependencies/integration: uses LLVM IR parser, new pass manager, target-machine setup, MCJIT, and static test arrays from `input_arrays.h`. Risks/study notes: hard exits on errors make this harness crash-like by design; comparison ops in generated IR may be semantically weakened upstream; undefined behavior in fuzzed IR can make “miscompile” signals noisy; the helper assumes fixed symbol/signature names.
