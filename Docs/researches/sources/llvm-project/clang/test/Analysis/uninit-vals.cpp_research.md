# Research: sources/llvm-project/clang/test/Analysis/uninit-vals.cpp

Source group: `group-005049-6cd9a339d455`
Grouped report: `Docs/researches/groups/group-005049-6cd9a339d455_research.md`

## `sources/llvm-project/clang/test/Analysis/uninit-vals.cpp`
- `Purpose:` C++ regression coverage for trivial copies involving undefined subobjects.
- `Key symbols/config:` `PerformTrivialCopyForUndefs::foo()` copies `c2->b.a` into `c1.b.a`; `gh_178797` exercises assignment of `UndefinedVal` inside a swap-like helper.
- `Dependencies/integration:` Built once with only `core.builtin` for no-crash and once with `core` for an expected uninitialized warning.
- `Risks/study notes:` The main contract is that trivial-copy code paths must survive undefined data even when undef-checking is disabled.
