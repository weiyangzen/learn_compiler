# Research: sources/llvm-project/clang/test/InterfaceStubs/merge-conflict-test.c

Source group: `group-005833-fc5e0dfb02f5`
Grouped report: `Docs/researches/groups/group-005833-fc5e0dfb02f5_research.md`

## `sources/llvm-project/clang/test/InterfaceStubs/merge-conflict-test.c`
Purpose: negative merge test for conflicting symbol kinds across inputs. Important symbol: `int foo;` conflicts with `foo` function from `driver-test.c`. Integration: validates merged interface-stub type mismatch diagnostics. Risk/study: useful for symbol-kind conflict handling, not frontend parsing.
