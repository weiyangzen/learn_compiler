# Research: sources/llvm-project/clang/lib/Tooling/Refactoring/AtomicChange.cpp

Source group: `group-005008-b084b5d89042`
Grouped report: `Docs/researches/groups/group-005008-b084b5d89042_research.md`

## `sources/llvm-project/clang/lib/Tooling/Refactoring/AtomicChange.cpp`

- Purpose: implements `AtomicChange`, YAML serialization, header insertion/removal handling, and application of grouped source changes.
- Important symbols: `NormalizedAtomicChange`, YAML `MappingTraits`, `AtomicChange` constructors/mutators, `applyAtomicChanges`, `createReplacementsForHeaders`, `combineReplacementsInChanges`, `getRangesForFormatting`.
- Core logic: stores file/key/error/header edits plus `Replacements`; serializes via normalization because internals are not directly exposed; when applying changes, converts synthetic header edits into concrete replacements, merges all replacements, optionally cleans up and reformats, sorts includes, then applies text edits.
- Dependencies: replacement YAML traits, clang-format cleanup/reformat/sortIncludes, replacement engine, LLVM error handling.
- Integration role: common currency for refactoring results and batch application, especially where edits include both code and include-graph changes.
- Risks: `operator==` does not compare inserted/removed headers; YAML-to-object conversion assumes replacement insertion cannot fail; formatting-range computation uses heuristics around offsets/newlines and comments mention known limitations.
- Study notes: the distinction between stored symbolic header edits and concrete text replacements is central.
