# Research: sources/llvm-project/clang/test/Analysis/stream-invalidate.c

Source group: `group-005047-113b6c8ceb59`
Grouped report: `Docs/researches/groups/group-005047-113b6c8ceb59_research.md`

## `sources/llvm-project/clang/test/Analysis/stream-invalidate.c`
- Purpose: checks which stream operations invalidate caller-visible buffers/outputs and which leave inputs untouched.
- Important config/symbols: `clang_analyzer_dump` is used to observe conjured vs preserved values after `fread`, `fwrite`, `fgets`, `fputs`, `fscanf`, `getdelim`, `fgetpos`, `fprintf`, and `vfscanf`.
- Dependencies/integration: depends on stream summaries marking destination regions as invalidated on operations that may write into them, and not invalidating pure inputs.
- Risks/study notes: comments flag current imprecision, especially `fscanf` partial-assignment handling and return-value reasoning. The `vfscanf` test is specifically about invalidation escaping through a helper call boundary, not only direct libc modeling.
