# Research: sources/llvm-project/clang/test/CodeGen/arm-long-calls.c

Source group: `group-005739-cf67c06400b0`
Grouped report: `Docs/researches/groups/group-005739-cf67c06400b0_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-long-calls.c`
Purpose: checks that `+long-calls` is reflected in emitted function `target-features` when enabled. The source body is trivial; the real subject is feature-attribute plumbing on a Thumbv7 iOS target. Risk is option loss between frontend parsing and IR attribute generation.
