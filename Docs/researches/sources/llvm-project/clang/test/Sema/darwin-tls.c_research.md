# Research: sources/llvm-project/clang/test/Sema/darwin-tls.c

Source group: `group-006052-0bfafcec37e7`
Grouped report: `Docs/researches/groups/group-006052-0bfafcec37e7_research.md`

## `sources/llvm-project/clang/test/Sema/darwin-tls.c`
Purpose: target-support matrix for `__thread` on Darwin OS/version triples. The file is compiled repeatedly expecting either the TLS support error or success.
Important symbols/config: `__thread int a;` and dummy `wibble;`. Integration role: ties target triple minimum versions to TLS availability in Sema. Risks/study notes: all behavior is in the RUN matrix; source is trivial, so failures likely come from target feature gating.
