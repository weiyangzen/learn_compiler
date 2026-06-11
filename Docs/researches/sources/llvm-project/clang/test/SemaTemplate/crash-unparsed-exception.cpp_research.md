# Research: sources/llvm-project/clang/test/SemaTemplate/crash-unparsed-exception.cpp

Source group: `group-006093-2d5ca3b57d7e`
Grouped report: `Docs/researches/groups/group-006093-2d5ca3b57d7e_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/crash-unparsed-exception.cpp`
Purpose: ensures parsing / Sema survives templates with old-style exception specifications embedded in nested template classes.

- Configuration: C++11 with exceptions enabled; `expected-no-diagnostics`.
- Important symbols: `C::D`, `~D() throw()`, `C::E`, and `B<int>`.
- Dependencies: parser treatment of exception specs in nested templates.
- Integration role: crash-prevention regression for unparsed exception specifications during template handling.
- Risks: narrow; this does not validate much semantic behavior beyond “accept this structure”.
- Study notes: useful as a minimal example where a nested template destructor with `throw()` appears inside another non-template aggregate.
