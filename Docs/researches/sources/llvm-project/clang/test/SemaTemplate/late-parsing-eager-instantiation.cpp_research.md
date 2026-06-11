# Research: sources/llvm-project/clang/test/SemaTemplate/late-parsing-eager-instantiation.cpp

Source group: `group-006095-e9ada5562426`
Grouped report: `Docs/researches/groups/group-006095-e9ada5562426_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/late-parsing-eager-instantiation.cpp`
Regression suite for eager instantiation behavior that still must surface diagnostics through late-parsed constructs. The first half uses `visit([](auto buffer) -> char { buffer->data(); })` inside `ArrayBuffer::data`, and the second uses `Awaiter::await_suspend` with `coroutine_handle<Promise>::promise()` returning a dereferenced null. Integration role is ensuring template bodies/lambdas are instantiated far enough to diagnose during semantic analysis; risks are tied to delayed parsing and warning timing.
