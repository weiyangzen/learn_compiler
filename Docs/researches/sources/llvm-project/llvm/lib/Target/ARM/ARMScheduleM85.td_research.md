# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMScheduleM85.td

Source group: `group-006485-bda692487d70`
Grouped report: `Docs/researches/groups/group-006485-bda692487d70_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMScheduleM85.td`
- Defines the Cortex-M85 machine scheduler model in TableGen: dual-issue, in-order (`MicroOpBufferSize = 0`), load latency 2, mispredict penalty 4, with timing normalized to EX2 and explicit notes for GP/FP cross-pipeline adjustments.
- The core content is resource modeling (`M85Unit*`), generic `WriteRes` / `ReadAdvance` mappings, then large `InstRW` regex tables for scalar ALU, load/store, VFP, and especially MVE instructions; it depends on ARM generic sched classes, instruction names, and predicates like `CheckRegOperand` / `CheckAll`.
- Integration-wise this feeds LLVM’s ARM scheduling/latency decisions for Cortex-M85; main risks are manual regex coverage, `CompleteModel = 0` fallback behavior, and multiple comments admitting approximations or later DAG overrides for MVE beat timing and accumulate bypasses.
