# Research: sources/llvm-project/llvm/include/llvm/Support/BranchProbability.h

Source group: `group-006231-f0ab3c151219`
Grouped report: `Docs/researches/groups/group-006231-f0ab3c151219_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/BranchProbability.h`
Implements a fixed-denominator branch probability type with unknown-state support, arithmetic, scaling, normalization, and formatted printing. Dependencies are minimal plus `raw_ostream`; it is shared between IR and machine-level profiling/heuristics, so numeric behavior is ABI-like within LLVM. Risks include special `UnknownN == UINT32_MAX` handling, saturation in arithmetic, and normalization logic that mutates inputs and treats unknown probabilities specially.
