# Research: sources/llvm-project/clang/test/AST/coroutine-source-location-crash.cpp

Source group: `group-005032-fa165dc8303b`
Grouped report: `Docs/researches/groups/group-005032-fa165dc8303b_research.md`

## `sources/llvm-project/clang/test/AST/coroutine-source-location-crash.cpp`
Regression against an AST-dump crash for `co_await` source locations, including PCH deserialization. It uses a minimal awaitable `A` and coroutine return type `coro_t`; role is stability of coroutine AST dumping rather than semantic depth.
