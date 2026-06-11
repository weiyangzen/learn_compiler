# Research: sources/llvm-project/clang/test/Driver/windows-lto.c

Source group: `group-005820-c027e19d7699`
Grouped report: `Docs/researches/groups/group-005820-c027e19d7699_research.md`

## `sources/llvm-project/clang/test/Driver/windows-lto.c`
Sanity test that Windows `-flto` / `-flto=thin` still drive `lld-link` with normal default libraries. It is mostly ensuring LTO mode does not perturb linker executable selection or basic link-line shape.
