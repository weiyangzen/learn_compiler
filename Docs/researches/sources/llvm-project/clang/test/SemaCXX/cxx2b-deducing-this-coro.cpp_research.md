# Research: sources/llvm-project/clang/test/SemaCXX/cxx2b-deducing-this-coro.cpp

Source group: `group-006070-e3f876172867`
Grouped report: `Docs/researches/groups/group-006070-e3f876172867_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx2b-deducing-this-coro.cpp`
- Purpose: tests interaction between explicit object parameters and coroutine promise selection/construction.
- Important symbols: `coro_test<T>` and its `promise_type`; specialization of `std::coroutine_traits<coro_test<S&>, Ret, P...>`; member coroutines `S::ok`, `ok2`, `ko`.
- Dependencies/configuration: includes `Inputs/std-coroutine.h`; runs in C++2b with `-Wno-coroutines-unsupported-target`.
- Integration role: ensures the explicit object parameter affects coroutine trait/promise instantiation and allocation correctly, including constructor candidate matching.
- Risks/study notes: failures here would indicate broken lowering from method syntax to coroutine signature, especially around whether `this` contributes to `coroutine_traits` parameters and promise construction.
