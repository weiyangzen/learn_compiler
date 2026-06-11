# Research: sources/llvm-project/clang/test/Sema/attr-availability-iosmac-infer-from-macos.c

Source group: `group-006047-b1010955bbc6`
Grouped report: `Docs/researches/groups/group-006047-b1010955bbc6_research.md`

## `sources/llvm-project/clang/test/Sema/attr-availability-iosmac-infer-from-macos.c`
Purpose: exercises Mac Catalyst inference from macOS availability with SDK settings, including deprecation/obsoletion remapping, future-version behavior, explicit iOS overrides, and minor-version mapping. Important symbols are `f0`..`f16`, `fObs`, `fAPItoDepr`, `dontRemapFutureVers`, `usage`, and `usage16`. Dependencies are Mac Catalyst triples plus a macOS SDK providing version-map data. Integration role: defines cross-platform remapping rules from macOS to macCatalyst. Risks/study notes: some remapped versions become specific macCatalyst minors (`13.3.1` etc.), so SDK metadata materially affects diagnostics.
