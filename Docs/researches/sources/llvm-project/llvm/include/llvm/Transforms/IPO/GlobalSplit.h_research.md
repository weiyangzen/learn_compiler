# Research: sources/llvm-project/llvm/include/llvm/Transforms/IPO/GlobalSplit.h

Source group: `group-006244-73838c58387e`
Grouped report: `Docs/researches/groups/group-006244-73838c58387e_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/IPO/GlobalSplit.h`
- Purpose: pass interface for splitting globals using `inrange` GEP annotations, especially vtables under the Itanium ABI.
- Important symbols: `GlobalSplitPass::run(Module &, ModuleAnalysisManager &)`.
- Dependencies/integration: comments tie it to whole-program virtual call optimization and CFI consumers.
- Risks/study notes: ABI- and metadata-sensitive; if frontends stop emitting `inrange` annotations, this pass has less to act on.
