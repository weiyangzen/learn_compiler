# Research: sources/llvm-project/clang/test/SemaCXX/warn-throw-out-noexcept-coro.cpp

Source group: `group-006084-f5455fd44930`
Grouped report: `Docs/researches/groups/group-006084-f5455fd44930_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-throw-out-noexcept-coro.cpp`
Purpose: regression test that throwing code inside coroutines does not spuriously trigger `-Wexceptions` “throw out of noexcept” diagnostics. Key pieces are the minimal `task<T>` / `promise<T>` coroutine types, a throwing `task` constructor and `unhandled_exception`, plus normal/noexcept coroutine functions and lambdas (`a_...` through `d_...`) that `throw` before `co_return`. Dependency is `Inputs/std-coroutine.h` and C++20 coroutine lowering; integration role is ensuring the warning machinery understands coroutine exception routing. Study note: `expected-no-diagnostics` means any future warning here is a regression.
