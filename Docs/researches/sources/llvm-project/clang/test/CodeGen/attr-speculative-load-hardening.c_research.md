# Research: sources/llvm-project/clang/test/CodeGen/attr-speculative-load-hardening.c

Source group: `group-005753-c2a9a2cb9504`
Grouped report: `Docs/researches/groups/group-005753-c2a9a2cb9504_research.md`

## `sources/llvm-project/clang/test/CodeGen/attr-speculative-load-hardening.c`
Purpose: checks propagation of `-mspeculative-load-hardening` into the LLVM `speculative_load_hardening` function attribute, and omission under `-mno-speculative-load-hardening`. `test1` is the anchor function. Integration is command-line security-mode plumbing; low complexity, but tied to backend-recognized attribute spelling.
