# Research: sources/llvm-project/clang/test/Analysis/new-ctor-null-throw.cpp

Source group: `group-005043-00b9b1edf079`
Grouped report: `Docs/researches/groups/group-005043-00b9b1edf079_research.md`

## `sources/llvm-project/clang/test/Analysis/new-ctor-null-throw.cpp`
Purpose: validates diagnostics for throwing `operator new/new[]` that illegally return null, with and without suppression of null-return paths. Important symbols are global `operator new` overloads and uses through arrays, field access, and method calls; integration role is enforcing the “throwing new must not return null” rule while checking downstream null-deref suppression behavior. Study note: the `SUPPRESSED` variant shows how `suppress-null-return-paths` alters only the follow-on dereference reports.
