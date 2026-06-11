# Research: sources/llvm-project/clang/test/CodeGen/2007-02-25-C-DotDotDot.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2007-02-25-C-DotDotDot.c`
Purpose: checks a zero-parameter static function is called with its true prototype, not varargs. Key symbols are `static float foo()` and `bar() { return foo()*10.0; }`; integration is call signature correctness.
