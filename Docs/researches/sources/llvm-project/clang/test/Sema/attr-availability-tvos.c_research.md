# Research: sources/llvm-project/clang/test/Sema/attr-availability-tvos.c

Source group: `group-006047-b1010955bbc6`
Grouped report: `Docs/researches/groups/group-006047-b1010955bbc6_research.md`

## `sources/llvm-project/clang/test/Sema/attr-availability-tvos.c`
Purpose: tests tvOS availability directly and via inferred iOS attrs, including explicit-platform precedence, conflicting redeclarations, and optional SDK version-map behavior. Important symbols are `f0`..`f11`, `f0_tvos`..`f6_tvos`, and corresponding test functions. Dependencies are tvOS triples with and without an AppleTVOS SDK. Integration role: defines how iOS availability maps to tvOS and when explicit tvOS attrs block that inheritance. Risks/study notes: `f11` demonstrates SDKSettings-driven remapping can change the reported deprecated version.
