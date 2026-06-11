# Research: sources/llvm-project/clang/lib/Format/AffectedRangeManager.cpp

Source group: `group-004907-f862407214c1`
Grouped report: `Docs/researches/groups/group-004907-f862407214c1_research.md`

## `sources/llvm-project/clang/lib/Format/AffectedRangeManager.cpp`
Computes which formatter `AnnotatedLine`s are “affected” by a set of `CharSourceRange`s, including recursive child lines, multi-line preprocessor directives, moved lines, continued comments, and closing braces tied to affected openings. Important methods are `computeAffectedLines`, `affectsCharSourceRange`, `affectsTokenRange`, `markAllAsAffected`, and `nonPPLineAffected`; dependencies are `FormatToken`, `AnnotatedLine`, `TokenAnnotator`, and `SourceManager`. Risks/study notes: PP directives are treated as all-or-nothing across continued lines, line-affection expands beyond direct token overlap via heuristics, and overlap checks are purely source-order based in the translation unit.
