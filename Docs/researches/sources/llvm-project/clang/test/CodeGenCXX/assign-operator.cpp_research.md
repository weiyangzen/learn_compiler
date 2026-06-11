# Research: sources/llvm-project/clang/test/CodeGenCXX/assign-operator.cpp

Source group: `group-005779-f4b4783ba563`
Grouped report: `Docs/researches/groups/group-005779-f4b4783ba563_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/assign-operator.cpp`
- Purpose: Covers ordinary overloaded assignment plus synthesized copy assignment on aggregates with mixed trivial/nontrivial members.
- Key points: `x::operator=(int)` is exercised by `a = 1u`; `(i += j) = 17` ensures assignment operators return assignable lvalues; in `C`, synthesized assignment must call `A::operator=` but memcpy the array of `B` because `B`’s defaulted assignment is trivial. Study note: the last case is the interesting one for memberwise assignment strategy.
