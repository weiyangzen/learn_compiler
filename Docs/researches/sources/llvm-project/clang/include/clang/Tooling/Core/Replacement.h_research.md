# Research: sources/llvm-project/clang/include/clang/Tooling/Core/Replacement.h

Source group: `group-004817-7aa4db8eb0fb`
Grouped report: `Docs/researches/groups/group-004817-7aa4db8eb0fb_research.md`

## `sources/llvm-project/clang/include/clang/Tooling/Core/Replacement.h`
- Central multi-TU editing abstraction: `Range`, `Replacement`, `ReplacementError`, and conflict-aware `Replacements`.
- Key operations are location-independent replacement construction, `Replacements::add` with order-independence/conflict checks, merging/canonicalization, shifted-position computation, bulk apply to `Rewriter` or raw code, and grouping by file.
- Risk/study note: semantics around overlapping deletions, same-offset insertions, and `UINT_MAX` special offsets are subtle and critical for deterministic refactoring behavior.
