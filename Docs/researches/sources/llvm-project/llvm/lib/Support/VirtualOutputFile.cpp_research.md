# Research: sources/llvm-project/llvm/lib/Support/VirtualOutputFile.cpp

Source group: `group-006392-6ce86104e804`
Grouped report: `Docs/researches/groups/group-006392-6ce86104e804_research.md`

## `sources/llvm-project/llvm/lib/Support/VirtualOutputFile.cpp`
- Purpose: implements `OutputFile` lifetime management and proxy-stream safety over `OutputFileImpl`.
- Important symbols/config: `TrackedProxy` enforces a single open proxy stream; `createProxy` rejects multiple proxies; `keep`, `discard`, and `destroy` guard close semantics and reset internal ownership state.
- Dependencies/integration/risks/study notes: depends on `raw_pwrite_stream_proxy` and `VirtualOutputError`; misuse is intentionally fatal in several paths (`already_closed`, `has_open_proxy`, `not_closed`), so this file is the key correctness guardrail for backend clients.
