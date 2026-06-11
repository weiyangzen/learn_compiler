# Research: sources/llvm-project/clang/test/Analysis/more-dtors-cfg-output.cpp

Source group: `group-005043-00b9b1edf079`
Grouped report: `Docs/researches/groups/group-005043-00b9b1edf079_research.md`

## `sources/llvm-project/clang/test/Analysis/more-dtors-cfg-output.cpp`
Purpose: exhaustive CFG dump regression for destructor placement under copy elision vs non-elision across C++14 and C++2a. Important symbols are deleted/copyable `Foo` and `Bar`, lambdas, statement expressions, aggregates, default arguments, arrays, and coroutine `co_return`; integration role is ABI/lifetime-sensitive CFG structure verification. Risks/study notes: multiple `FIXME`s record known default-argument and coroutine CFG gaps, and many checks are version-dependent because copy elision rules changed.
