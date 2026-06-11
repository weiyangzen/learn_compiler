# Research: sources/llvm-project/clang/test/Sema/attr-availability-ios-fallback-aligned-versions.c

Source group: `group-006047-b1010955bbc6`
Grouped report: `Docs/researches/groups/group-006047-b1010955bbc6_research.md`

## `sources/llvm-project/clang/test/Sema/attr-availability-ios-fallback-aligned-versions.c`
Purpose: no-diagnostic test ensuring iOS availability fallbacks remain valid on watchOS/tvOS/visionOS after a common version bump. Important symbols are `iOSExistingAPI`, `iOSExistingAPI2`, and `testAvailabilityCheck`. Dependencies are several Apple triples and XROS SDK mapping. Integration role: smoke test that aligned-version fallback logic does not over-diagnose across derived platforms. Risk/study note: purely acceptance-oriented.
