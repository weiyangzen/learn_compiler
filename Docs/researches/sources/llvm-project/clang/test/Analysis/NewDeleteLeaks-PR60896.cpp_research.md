# Research: sources/llvm-project/clang/test/Analysis/NewDeleteLeaks-PR60896.cpp

Source group: `group-005035-233998162bcf`
Grouped report: `Docs/researches/groups/group-005035-233998162bcf_research.md`

## `sources/llvm-project/clang/test/Analysis/NewDeleteLeaks-PR60896.cpp`
Regression suite for smart-pointer ownership heuristics in the leak checker. It uses fake `unique_ptr`/`shared_ptr` types whose destructors intentionally do not free memory, relying on name-based ownership trust; tests cover temporaries, base-class fields, multiple by-value owning args, mixed raw/smart ownership, direct constructor escape, and a variadic smart-pointer constructor bounds case. Main risk is heuristic behavior: by design, class naming and field ownership patterns affect leak suppression.
