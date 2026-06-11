# Research: sources/llvm-project/clang/test/Sema/lit.local.cfg

Source group: `group-006054-2cb2a6a25d76`
Grouped report: `Docs/researches/groups/group-006054-2cb2a6a25d76_research.md`

## `sources/llvm-project/clang/test/Sema/lit.local.cfg`
Purpose: local lit configuration forbidding use of the Clang driver in Sema tests. Important symbols/config: prepends a `%clang` substitution with the text `*** Do not use the driver in Sema tests. ***`; integration role is harness policy enforcement for this test directory; risk/study note: this affects how future tests must be written, not compiler semantics.
