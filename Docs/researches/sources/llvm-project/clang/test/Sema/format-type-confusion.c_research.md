# Research: sources/llvm-project/clang/test/Sema/format-type-confusion.c

Source group: `group-006054-2cb2a6a25d76`
Grouped report: `Docs/researches/groups/group-006054-2cb2a6a25d76_research.md`

## `sources/llvm-project/clang/test/Sema/format-type-confusion.c`
Purpose: isolates `-Wformat-type-confusion` from general format checking by warning on suspicious but promotion-compatible small integer and `_Bool` uses. Important symbols/config: `FMT` macro with `%hd/%hu/%d/%u/%hhd/%hhu/%c`, and `-Wno-format -Wformat-type-confusion`; integration role is a policy test for “likely misuse” diagnostics beyond strict type compatibility; risk/study note: this warning intentionally fires even where ABI promotions make the call technically passable.
