# Research: sources/llvm-project/clang/test/DebugInfo/Generic/lifetime-debuginfo-2.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/lifetime-debuginfo-2.c`
Purpose: similar to the prior test, but specifically ensures inserted `lifetime.end` does not move return debug info to the closing brace as if it were a destructor. Key symbols are `test`, branch-local `r`, and final `return res;`. Integration is destructor/end-scope heuristics versus lifetime instrumentation; risk is incorrect end-of-scope attribution.
