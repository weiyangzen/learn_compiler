# Research: sources/llvm-project/clang/test/AST/coroutine-co_yield-source-range.cpp

Source group: `group-005032-fa165dc8303b`
Grouped report: `Docs/researches/groups/group-005032-fa165dc8303b_research.md`

## `sources/llvm-project/clang/test/AST/coroutine-co_yield-source-range.cpp`
AST-dump regression for source ranges and lowering structure of `co_yield`, `co_return`, and `co_await` in a coroutine using visible `std-coroutine.h`. Important symbol is `Chat::promise_type`; integration role is preserving precise AST source locations for coroutine expressions.
