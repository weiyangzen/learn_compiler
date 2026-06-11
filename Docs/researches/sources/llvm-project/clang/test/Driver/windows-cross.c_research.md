# Research: sources/llvm-project/clang/test/Driver/windows-cross.c

Source group: `group-005820-c027e19d7699`
Grouped report: `Docs/researches/groups/group-005820-c027e19d7699_research.md`

## `sources/llvm-project/clang/test/Driver/windows-cross.c`
Extensive Windows cross-linking test for ARM Itanium targets with GNU-style `ld` and alternate `lld-link` names. It validates startup entrypoints, dynamic vs static, runtime library selection, sanitizer libraries, shared-library import lib generation, `-nostartfiles` / `-nodefaultlibs`, and include ordering for `-isystem-after`. This file is a major integration reference for non-MSVC Windows toolchain wiring.
