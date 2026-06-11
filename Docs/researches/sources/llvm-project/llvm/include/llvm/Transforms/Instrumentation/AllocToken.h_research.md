# Research: sources/llvm-project/llvm/include/llvm/Transforms/Instrumentation/AllocToken.h

Source group: `group-006244-73838c58387e`
Grouped report: `Docs/researches/groups/group-006244-73838c58387e_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Instrumentation/AllocToken.h`
- Purpose: declares a module pass that rewrites allocation calls to token-aware allocation APIs.
- Important symbols: `AllocTokenOptions` (`Mode`, `MaxTokens`, `FastABI`, `Extended`), `AllocTokenPass`.
- Dependencies/integration: depends on `llvm/Support/AllocToken.h`; described as using source-level properties to choose token-enabled allocation functions.
- Risks/study notes: explicitly ABI-affecting instrumentation/rewrite pass; `FastABI` and `Extended` imply alternate runtime calling conventions or richer token payloads.
