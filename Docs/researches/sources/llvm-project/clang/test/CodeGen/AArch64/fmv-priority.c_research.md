# Research: sources/llvm-project/clang/test/CodeGen/AArch64/fmv-priority.c

Source group: `group-005103-af361b4d6523`
Grouped report: `Docs/researches/groups/group-005103-af361b4d6523_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/fmv-priority.c`
Purpose: validates FMV resolver priority when competing versions have expanded dependencies, ensuring priority is based on declared features rather than dependency side effects.
Important symbols/configuration: declarations for `fn` with `target_version("sme2+wfxt")` and `target_version("sme2+rcpc2")`, plus a defined `default` and `call()`. The comment at top explains the intended priority bit ordering.
Dependencies/integration role: checks resolver chooses `fn._Msme2Mwfxt` before `fn._Mrcpc2Msme2` when both match, despite shared dependency expansion.
Risks/study notes: the file relies on resolver emission behavior from declarations alone; bodies are only provided for `default`. The numeric masks encode both feature presence and the dependency-expanded matching set.
