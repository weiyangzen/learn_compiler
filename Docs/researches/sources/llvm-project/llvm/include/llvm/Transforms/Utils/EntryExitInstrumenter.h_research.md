# Research: sources/llvm-project/llvm/include/llvm/Transforms/Utils/EntryExitInstrumenter.h

Source group: `group-006246-7bfbddad1351`
Grouped report: `Docs/researches/groups/group-006246-7bfbddad1351_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/EntryExitInstrumenter.h`
- Purpose: function entry/exit instrumentation pass for `mcount`, `__cyg_profile_func_enter/exit`, and similar hooks.
- Important symbols/config: `EntryExitInstrumenterPass(bool PostInlining)`, `run`, `printPipeline`; `PostInlining` selects pre- vs post-inline behavior.
- Dependencies/integration: required function pass in the new PM; pipeline-printing support indicates explicit pass naming matters.
- Risks/study notes: entry/exit instrumentation timing relative to inlining is first-class API surface; instrumentation placement must preserve CFG/return semantics and any unwinding paths.
