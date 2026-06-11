# Research: sources/llvm-project/clang/test/Analysis/c11lock.c

Source group: `group-005037-9ce4c615527d`
Grouped report: `Docs/researches/groups/group-005037-9ce4c615527d_research.md`

## `sources/llvm-project/clang/test/Analysis/c11lock.c`
Purpose: exercises `alpha.core.C11Lock` on `mtx_*` APIs with success/error constants. Key symbols are lock/unlock/init/destroy calls, plus `thrd_success`/`thrd_error`; scenarios cover double-lock, double-unlock, lock-order reversal, and try/timed lock patterns. Integration role: models C11 mutex state transitions. Risks/study notes: comments document current gaps for missing unlock/destroy diagnostics and the checker’s assumption that `thrd_success == 0`.
