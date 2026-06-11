# Research: sources/llvm-project/clang/test/CodeGen/memcpy-inline-builtin-no-extern.c

Source group: `group-005770-f56b703faac1`
Grouped report: `Docs/researches/groups/group-005770-f56b703faac1_research.md`

## `sources/llvm-project/clang/test/CodeGen/memcpy-inline-builtin-no-extern.c`
Purpose: verifies synthesized builtin-inline helper symbols become `internal`, even without `extern` on one inline definition. Key symbols/config: inline `memcmp` and `memcpy`, renamed helpers `memcmp.inline`/`memcpy.inline`, and wrappers `bar`/`foo`; integration role is linkage hygiene coverage for builtin inline lowering; study note is symbol visibility, not call semantics, is the main contract.
