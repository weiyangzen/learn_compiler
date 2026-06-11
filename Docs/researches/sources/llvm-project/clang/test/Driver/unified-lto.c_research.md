# Research: sources/llvm-project/clang/test/Driver/unified-lto.c

Source group: `group-005820-c027e19d7699`
Grouped report: `Docs/researches/groups/group-005820-c027e19d7699_research.md`

## `sources/llvm-project/clang/test/Driver/unified-lto.c`
Covers `-funified-lto` handling, especially when it should emit `-flto-unit` and how PlayStation targets map unified LTO into linker `--lto=` choices. Important symbols are `UNIT`, `NOUNIT`, `LTOFULL`, `LTOTHIN`, and `NOLTO` check prefixes. Risk area is split ownership between cc1 flags and linker flags, especially on PS4/PS5 defaults.
