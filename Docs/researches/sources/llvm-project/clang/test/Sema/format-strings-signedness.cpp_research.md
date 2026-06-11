# Research: sources/llvm-project/clang/test/Sema/format-strings-signedness.cpp

Source group: `group-006054-2cb2a6a25d76`
Grouped report: `Docs/researches/groups/group-006054-2cb2a6a25d76_research.md`

## `sources/llvm-project/clang/test/Sema/format-strings-signedness.cpp`
Purpose: targeted C++ regression for signedness checking on a variadic template function carrying a `format(printf)` attribute. Important symbols/config: `GH161075::format`, ignored `-Wgcc-compat`, and `bool` passed through `%hhu`; integration role is ensuring attribute-driven checking survives template instantiation in C++; risk/study note: it specifically tests that `bool` is not silently accepted where signedness matters.
