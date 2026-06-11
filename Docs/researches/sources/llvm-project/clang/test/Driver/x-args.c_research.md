# Research: sources/llvm-project/clang/test/Driver/x-args.c

Source group: `group-005820-c027e19d7699`
Grouped report: `Docs/researches/groups/group-005820-c027e19d7699_research.md`

## `sources/llvm-project/clang/test/Driver/x-args.c`
Tests `-x` language mode scoping: `-xc` before inputs is fine, but `-x c++` after the last input must warn that it has no effect. Includes a `clang_cl` syntax-only case to keep behavior aligned across frontends.
