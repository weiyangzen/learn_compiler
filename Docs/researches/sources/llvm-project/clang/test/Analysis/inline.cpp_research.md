# Research: sources/llvm-project/clang/test/Analysis/inline.cpp

Source group: `group-005041-5a5a3e3c43a4`
Grouped report: `Docs/researches/groups/group-005041-5a5a3e3c43a4_research.md`

## `sources/llvm-project/clang/test/Analysis/inline.cpp`
Purpose: broad C++ IPA inlining testbed for nonvirtual/virtual dispatch, devirtualization, default arguments, placement new, allocator inlining, sister-cast dynamic types, qualified calls, and covariant returns. Important symbols include placement `operator new`, base class `A`/derived `One`, namespaces `PureVirtualParent`, `PR13569`, `Invalidation`, `DefaultArgs`, `OperatorNew`, `VirtualWithSisterCasts`, and `rdar12409977`. Dependencies are core/unix.Malloc/debug checkers with `ipa=inlining` and `c++-allocator-inlining=true`. Risks/study notes: this file concentrates several historic crashers and soundness gaps, especially around devirtualization through unusual casts and floating/reference default-argument precision.
