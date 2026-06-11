# Research: sources/llvm-project/clang/test/Driver/darwin-static-lib.c

Source group: `group-005808-5c9bf688d676`
Grouped report: `Docs/researches/groups/group-005808-5c9bf688d676_research.md`

## `sources/llvm-project/clang/test/Driver/darwin-static-lib.c`
Purpose: checks `--emit-static-lib` on Darwin uses `libtool -static -D -no_warning_for_no_symbols` and respects `-o`. Role: static-library output pipeline regression test. Risk: tool selection and default output naming.
