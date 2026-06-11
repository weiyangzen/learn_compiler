# Research: sources/llvm-project/clang/test/Driver/nostdlibinc.c

Source group: `group-005814-f3bf1114224a`
Grouped report: `Docs/researches/groups/group-005814-f3bf1114224a_research.md`

## `sources/llvm-project/clang/test/Driver/nostdlibinc.c`
- Purpose: checks `-nostdlibinc` still allows Clang builtin headers but hides system C headers.
- Important configuration: `__has_include("stddef.h")` must succeed; `stdlib.h` must not.
- Dependencies/integration: include-path partitioning between builtin and system headers.
- Risks/study notes: precise semantic difference between `-nostdlibinc` and broader include suppression flags.
