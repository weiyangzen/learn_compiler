# Research: sources/llvm-project/clang-tools-extra/clangd/benchmarks/CompletionModel/DecisionForestBenchmark.cpp

## Purpose
`DecisionForestBenchmark.cpp` measures latency of clangd's code-completion decision forest scoring path by repeatedly evaluating generated random `Example` inputs.

## Important APIs/data structures
The file uses `Example` setters from `CompletionModel.h`, calls `Evaluate(E)`, defines `generateRandomDataset`, `runDecisionForestPrediction`, and benchmark function `decisionForestPredict`, then registers it with `BENCHMARK` and `BENCHMARK_MAIN`.

## Control flow
For each benchmark iteration, timing is paused, `srand(0)`-seeded random data is generated for one million examples, timing resumes, and every example is passed to `Evaluate`. The random features cover booleans, integer counts, floating scores, categorical fields, and sentinel unavailable-distance values.

## Dependencies
The benchmark depends on clangd `CompletionModel.h`, Google Benchmark, LLVM `StringRef`, and C random functions via `<random>`/`rand` usage. It is linked by the completion-model benchmark CMake file.

## Integration points
This is a standalone benchmark target for maintainers tuning completion ranking. It exercises model evaluation without requiring an editor session, AST, index, or real completion results.

## Risks
The dataset is synthetic and may not match real completion feature distributions. Dataset generation is outside the timed region, so allocation and feature construction costs are excluded. `rand()` and `srand(0)` are simple and deterministic enough for repeatability but not a robust statistical workload.

## Test/build signals
Build success requires the generated or checked-in completion model API to expose the fields set here and the `Evaluate` function. Runtime benchmark output provides latency measurements for prediction only.
