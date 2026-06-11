# Research: sources/llvm-project/clang/test/Analysis/cert/env34-c.c

Source group: `group-005037-9ce4c615527d`
Grouped report: `Docs/researches/groups/group-005037-9ce4c615527d_research.md`

## `sources/llvm-project/clang/test/Analysis/cert/env34-c.c`
Purpose: detailed invalidation matrix for `getenv`, `setlocale`, `strerror`, `asctime`, and `localeconv` under strict `InvalidatingGetEnv=true`. Key symbols are many `getenv_test*` functions that vary reassignment, branching, aliasing, and call-site propagation. Integration role: validates path-sensitive invalidation of returned static buffers and note chains in text output. Risks/study notes: `localeconv_test2` documents a known false negative.
