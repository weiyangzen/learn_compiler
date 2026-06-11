# Research: sources/llvm-project/clang/test/Sema/attr-availability-android.c

Source group: `group-006047-b1010955bbc6`
Grouped report: `Docs/researches/groups/group-006047-b1010955bbc6_research.md`

## `sources/llvm-project/clang/test/Sema/attr-availability-android.c`
Purpose: verifies Android availability diagnostics for introduced/deprecated/obsoleted/unavailable APIs and optional partial-availability warnings. Important symbols are `f0`..`f5`, `test`, and enum constants `foo/bar/bar1`. Dependencies are Android deployment-target logic and `-Wpartial-availability`. Integration role: ensures availability attrs drive call-site diagnostics consistently in C and on enum declarations. Risks/study notes: one function mixes Android and iOS attrs to prove platform filtering.
