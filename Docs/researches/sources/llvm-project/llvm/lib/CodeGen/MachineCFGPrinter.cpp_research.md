# Research: sources/llvm-project/llvm/lib/CodeGen/MachineCFGPrinter.cpp

Source group: `group-006289-608d39e80ddc`
Grouped report: `Docs/researches/groups/group-006289-608d39e80ddc_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/MachineCFGPrinter.cpp`
- Purpose: emits machine CFGs as DOT files for debugging/visualization.
- Important symbols/config: hidden CLI options `mcfg-func-name`, `mcfg-dot-filename-prefix`, and `dot-mcfg-only`; helper `writeMCFGToDotFile`; `DOTMachineFuncInfo` is the graph adapter.
- Dependencies: uses `GraphWriter`, `MachineCFGPrinter.h`, `MachinePassManager`, and `MachineFunctionPass`.
- Integration role: exposed as both legacy and new-PM passes; preserves analyses/CFG and only performs side-effecting file output.
- Risks: filename is derived directly from prefix + function name; write failures only report to `errs()`, with no hard failure or retry.
- Study notes: filtering is substring-based (`contains`), so the pass is intended for targeted debugging, not batch-quality reporting.
