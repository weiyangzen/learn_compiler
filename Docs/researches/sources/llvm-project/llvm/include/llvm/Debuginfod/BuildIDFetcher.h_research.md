# Research: sources/llvm-project/llvm/include/llvm/Debuginfod/BuildIDFetcher.h

Source group: `group-006188-f96ba95e0760`
Grouped report: `Docs/researches/groups/group-006188-f96ba95e0760_research.md`

## `sources/llvm-project/llvm/include/llvm/Debuginfod/BuildIDFetcher.h`
Concrete `object::BuildIDFetcher` that uses debuginfod to resolve build ids to local debug-file paths. The only added behavior is overriding `fetch`, while inheriting debug-file-directory handling from the base fetcher. Dependencies are `llvm/Object/BuildID.h`. Integration-wise this plugs into `LLVMSymbolizer` via `setBuildIDFetcher`. Risk/study note: actual network/cache policy is outside this header.
