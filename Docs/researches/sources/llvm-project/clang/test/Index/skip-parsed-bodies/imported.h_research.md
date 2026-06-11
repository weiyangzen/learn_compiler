# Research: sources/llvm-project/clang/test/Index/skip-parsed-bodies/imported.h

Source group: `group-005832-0e8a67dcc5e5`
Grouped report: `Docs/researches/groups/group-005832-0e8a67dcc5e5_research.md`

## `sources/llvm-project/clang/test/Index/skip-parsed-bodies/imported.h`
Purpose: imported header used to test skipped-body indexing through `#import`. Key symbols are `extern int some_val;` and `static inline int imp_foo()` whose body references `some_val` and undefined `undef_impval`. Integration role: when bodies are parsed, this should emit a variable reference and diagnostic; when skipped, only declaration metadata should remain.
