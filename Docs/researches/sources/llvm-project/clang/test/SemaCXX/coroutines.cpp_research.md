# Research: sources/llvm-project/clang/test/SemaCXX/coroutines.cpp

Source group: `group-006067-3cd8692bf53d`
Grouped report: `Docs/researches/groups/group-006067-3cd8692bf53d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/coroutines.cpp`
Purpose: umbrella coroutine Sema test covering missing `coroutine_traits`, missing/ill-formed promise members, awaitable protocol validation, `co_yield`/`co_return` lookup, catch-handler restrictions, constexpr/deduced-return bans, operator `co_await` lookup in dependent and nondependent cases, allocator hooks, promise constructor selection, member-function `coroutine_traits` argument formation, and assorted warning behavior. Important symbols include the generic `coro<Promise>` return type, many `bad_promise_*` / `good_promise_*` structs, and FileCheck-based ordering checks. Integration role is the main regression net for coroutine semantics; risk is very high diagnostic coupling because many tests assert specific notes, access-control failures, and template-instantiation paths.
