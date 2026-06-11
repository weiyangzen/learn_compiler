# Research: sources/llvm-project/clang/test/Driver/fat-lto-objects.c

Source group: `group-005808-5c9bf688d676`
Grouped report: `Docs/researches/groups/group-005808-5c9bf688d676_research.md`

## `sources/llvm-project/clang/test/Driver/fat-lto-objects.c`
Purpose: tests `-ffat-lto-objects` across compile modes (`-c`, `-S`, `-emit-llvm`), enable/disable interaction with `-flto`, unused-arg behavior under `-fdriver-only`, and lld `--fat-lto-objects` forwarding. Role: fat-LTO object pipeline contract. Risk: compile-mode-specific staging and linker cooperation.
