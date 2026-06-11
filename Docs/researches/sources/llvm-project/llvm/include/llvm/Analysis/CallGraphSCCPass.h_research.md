# Research: sources/llvm-project/llvm/include/llvm/Analysis/CallGraphSCCPass.h

Source group: `group-006157-66d4ecd9bbca`
Grouped report: `Docs/researches/groups/group-006157-66d4ecd9bbca_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/CallGraphSCCPass.h`
- Purpose: legacy pass-manager base class for bottom-up passes over SCCs of the old `CallGraph`.
- Important symbols: `CallGraphSCCPass` lifecycle hooks (`doInitialization`, `runOnSCC`, `doFinalization`), `CallGraphSCC` wrapper over SCC node lists with `ReplaceNode`/`DeleteNode`, and `DummyCGSCCPass`.
- Dependencies/integration: legacy `Pass`/`PMStack` infrastructure and old `CallGraph`, not `LazyCallGraph`.
- Risks: legacy passes that mutate SCC membership must explicitly update SCC state or the pass manager may dereference stale pointers; this API coexists with newer CGSCC infrastructure, so mixing models needs care.
- Study notes: useful mainly when reading old interprocedural passes that have not migrated to the new pass manager.
