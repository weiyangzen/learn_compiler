# Research: sources/llvm-project/llvm/include/llvm/Analysis/UniformityAnalysis.h

Source group: `group-006163-537902d015ad`
Grouped report: `Docs/researches/groups/group-006163-537902d015ad_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/UniformityAnalysis.h`
- **Purpose:** Binds LLVM IR (`SSAContext`) to the generic uniformity framework and exposes analysis/printer/legacy-pass wrappers.
- **Important symbols/configuration:** `extern template class GenericUniformityInfo<SSAContext>;`, `using UniformityInfo = GenericUniformityInfo<SSAContext>;`, `UniformityInfoAnalysis`, `UniformityInfoPrinterPass`, `UniformityInfoWrapperPass`.
- **Dependencies:** Generic uniformity infrastructure, `SSAContext`, pass manager, legacy `FunctionPass`.
- **Integration role:** Computes per-function uniformity information for GPU/SIMT-sensitive analyses and potentially for target hooks such as `TTI::getValueUniformity()` or divergence-related decisions.
- **Risks:** The header notes TODOs for verification only; no visible validation safeguards. Legacy wrapper stores `Function *Fn` and `UniformityInfo UI`, so lifecycle/reset correctness matters in implementation.
- **Study notes:** This file is a thin adaptation layer. The substantive analysis algorithm lives in the generic template, not here.
