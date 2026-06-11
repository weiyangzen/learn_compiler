# Research: sources/llvm-project/clang/test/PCH/Inputs/cxx11-statement-attributes.h

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/Inputs/cxx11-statement-attributes.h`
Purpose: header-only template used to verify statement attribute serialization. Important symbol is `template<const int N> int f(int n)` containing `[[clang::fallthrough]]` plus an intentionally missing fallthrough annotation on the next case. Dependencies/integration: statement attributes in templates, warning emission on instantiation, and PCH round-trip. Risk/study note: warning source locations must continue to point into the header.
