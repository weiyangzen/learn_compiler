# Research: sources/llvm-project/llvm/benchmarks/SandboxIRBench.cpp

Source group: `group-006141-7251bda3171f`
Grouped report: `Docs/researches/groups/group-006141-7251bda3171f_research.md`

## `sources/llvm-project/llvm/benchmarks/SandboxIRBench.cpp`
- Purpose: Google Benchmark suite comparing selected SandboxIR operations against native LLVM IR: SandboxIR construction, basic-block iteration, `getType()`, `replaceAllUsesWith`, and `replaceUsesOfWith`.
- Key symbols: `IR` mode enum, `TypeSelect`, `genIR`, `finalize`, IR text generators, and templated benchmark bodies. Sandbox tracking is toggled via `sandboxir::Context::save/accept`.
- Dependencies/integration: uses `parseAssemblyString`, LLVM IR classes, SandboxIR wrappers, and `benchmark`. It is a microbenchmark harness, not correctness coverage.
- Risks/study notes: benchmarks mutate IR in-loop (`RAUW`, `RUOW`) without restoring original state, so later iterations run on already-modified graphs; tracking cost is intentionally included only where `save/accept` surrounds measured work.
