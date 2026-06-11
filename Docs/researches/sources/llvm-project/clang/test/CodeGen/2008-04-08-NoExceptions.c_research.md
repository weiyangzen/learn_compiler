# Research: sources/llvm-project/clang/test/CodeGen/2008-04-08-NoExceptions.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2008-04-08-NoExceptions.c`
Purpose: checks emitted IR function attributes do not incorrectly propagate `nounwind` to a normal call when exceptions are enabled/possible. Key symbols are `f()` and `g()`; integration is function/call-site attribute modeling.
