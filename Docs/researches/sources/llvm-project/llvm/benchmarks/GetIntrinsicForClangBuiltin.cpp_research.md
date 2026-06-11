# Research: sources/llvm-project/llvm/benchmarks/GetIntrinsicForClangBuiltin.cpp

Source group: `group-006140-77b9998f63f5`
Grouped report: `Docs/researches/groups/group-006140-77b9998f63f5_research.md`

## `sources/llvm-project/llvm/benchmarks/GetIntrinsicForClangBuiltin.cpp`
- Purpose: benchmarks mapping frontend builtin names plus optional target prefixes to LLVM intrinsic IDs.
- Important symbols/configuration: builtin sample array includes generic and target-specific names; target array spans `""`, `aarch64`, `amdgcn`, `mips`, `nvvm`, `r600`, `riscv`; benchmarks `BM_GetIntrinsicForClangBuiltin` and worst-case-ish `BM_GetIntrinsicForClangBuiltinHexagonFirst`.
- Dependencies: Google Benchmark and `llvm/IR/Intrinsics.h`.
- Integration role: performance coverage for a lookup path directly relevant to Clang builtin lowering into LLVM IR intrinsics.
- Risks: target list is selective and may underrepresent dense builtin namespaces beyond Hexagon; return value is ignored except via call execution, so only lookup speed matters.
- Study notes: this file is one of the clearer Clang/LLVM bridge benchmarks because it measures an API explicitly named for Clang builtin mapping.
