# Research: sources/llvm-project/clang/test/CXX/except/except.spec/p13-friend.cpp

Source group: `group-005096-fd7471c722b4`
Grouped report: `Docs/researches/groups/group-005096-fd7471c722b4_research.md`

## `sources/llvm-project/clang/test/CXX/except/except.spec/p13-friend.cpp`
- Validates friend declarations whose exception specifications reference class members, including template instantiation timing. `N0` is the accepted case; `N1` intentionally trips a not-yet-instantiated `x` member inside a friend `noexcept(x)`.
- Important symbols are `friend void g() noexcept(x);` inside templated `A<T>`. Integration role is friend + template exception-spec instantiation ordering; risk is the noted `FIXME` that error emission depends on broader compilation state.
