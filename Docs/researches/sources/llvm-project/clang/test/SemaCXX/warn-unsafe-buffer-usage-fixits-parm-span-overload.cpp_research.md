# Research: sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-fixits-parm-span-overload.cpp

Source group: `group-006084-f5455fd44930`
Grouped report: `Docs/researches/groups/group-006084-f5455fd44930_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-fixits-parm-span-overload.cpp`
Purpose: validates that parameter fix-its are suppressed for overloaded functions, but still produced for distinct namespace-qualified functions with no overload conflict. Key cases are plain overloads, included-header overloads, namespace-local non-overloads, and out-of-line namespace member definitions. Dependency is the companion header for `baz`; integration role is avoiding ambiguous API rewrites. Study note: namespace qualification is treated as part of function identity for fix-it eligibility.
