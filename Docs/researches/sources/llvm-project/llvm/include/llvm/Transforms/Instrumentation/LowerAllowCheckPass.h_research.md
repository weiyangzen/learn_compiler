# Research: sources/llvm-project/llvm/include/llvm/Transforms/Instrumentation/LowerAllowCheckPass.h

Source group: `group-006245-9b7ceee46d36`
Grouped report: `Docs/researches/groups/group-006245-9b7ceee46d36_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Instrumentation/LowerAllowCheckPass.h`
Purpose: declares a pass that removes optional expensive checks such as hot-path UBSan traps. Key symbols: `LowerAllowCheckPass::Options` (`cutoffs`, `runtime_check`), `IsRequested`, `printPipeline`, stored `Opts`. Dependencies: function PM and `Pass.h`. Integration: pass behavior is externally configurable via cutoffs/runtime-check selection, implying command-line or pipeline-driven tuning. Risks/study notes: semantics depend heavily on option values; this is a transformation that intentionally trades checking strength for performance.
