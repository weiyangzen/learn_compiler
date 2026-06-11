# Research: sources/llvm-project/clang/test/Driver/ms-define-stdc.c

Source group: `group-005814-f3bf1114224a`
Grouped report: `Docs/researches/groups/group-005814-f3bf1114224a_research.md`

## `sources/llvm-project/clang/test/Driver/ms-define-stdc.c`
- Purpose: verifies MSVC-style `/Zc:__STDC__-` in `clang-cl` and rejects nonexistent GNU-style negative flag.
- Important configuration: `/Zc:__STDC__-` is ignored with “argument unused”; `-fno-ms-define-stdc` is an unknown argument.
- Dependencies/integration: mixes `clang-cl` and `clang` frontends to confirm spelling boundaries.
- Risks/study notes: this is mostly a command-line compatibility test, not macro-semantics coverage.
