# Research: sources/llvm-project/llvm/include/llvm/Transforms/IPO/CalledValuePropagation.h

Source group: `group-006244-73838c58387e`
Grouped report: `Docs/researches/groups/group-006244-73838c58387e_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/IPO/CalledValuePropagation.h`
- Purpose: exposes a module pass that attaches `!callees` metadata to indirect calls when analysis can bound targets to a small set.
- Important symbols: `CalledValuePropagationPass::run(Module &, ModuleAnalysisManager &)`.
- Dependencies/integration: new-PM module pass only; comments say it is driven by sparse propagation analysis, but this header intentionally keeps the surface minimal.
- Risks/study notes: metadata quality directly affects devirtualization/inlining consumers; because the API has no knobs, behavior is controlled elsewhere, not by pass construction.
