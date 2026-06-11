# Research: sources/llvm-project/clang/test/Driver/warning-options_pedantic.cpp

Source group: `group-005820-c027e19d7699`
Grouped report: `Docs/researches/groups/group-005820-c027e19d7699_research.md`

## `sources/llvm-project/clang/test/Driver/warning-options_pedantic.cpp`
Precedence test for `-pedantic`, `-Wpedantic`, and `-no-pedantic`, carefully avoiding false matches against linker lines. It documents that `-Wpedantic` can re-enable pedantic after `-no-pedantic`, while later `-no-pedantic` suppresses it.
