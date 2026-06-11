# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUPassRegistry.def

Source group: `group-006439-1da394222029`
Grouped report: `Docs/researches/groups/group-006439-1da394222029_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUPassRegistry.def`
Purpose: central X-macro registry for AMDGPU backend passes and analyses across PM layers.

Important symbols/configuration:
- Declares module, CGSCC, function, function-analysis, machine-function analysis, and machine-function pass entries.
- Registers `amdgpu-next-use-analysis` as a machine-function analysis and `print<amdgpu-next-use-analysis>` as a printer pass.
- Includes module pass `amdgpu-perf-hint`, kernel-arg preload passes, AGPR prep, GlobalISel combiners, and many SI/GCN passes.
- Parameterized entries exist for `amdgpu-attributor` and `amdgpu-atomic-optimizer`.

Dependencies/integration:
- Consumed by pass builder / registry code via macro redefinition.
- Ties together the concrete pass classes implemented in this directory.

Risks:
- Ordering and exact string names are ABI-like for pass pipelines and tests.
- One visible typo/oddity worth watching: `MACHINE_FUNCTION_PASS("si-fold-operands", SIFoldOperandsPass());` has a trailing semicolon unlike neighboring entries.

Study notes:
- Useful map for locating where the analyzed files sit in the broader backend pipeline.
