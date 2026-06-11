# Research: sources/llvm-project/clang/test/Layout/watchos-standard-layout.cpp

Source group: `group-005835-295658e31750`
Grouped report: `Docs/researches/groups/group-005835-295658e31750_research.md`

## `sources/llvm-project/clang/test/Layout/watchos-standard-layout.cpp`
Purpose: checks tail-padding reuse decisions for WatchOS ABI still follow the older C++11 POD/standard-layout rule, not newer standard-layout wording. Important symbols/config: `A/B/C` and `D/E/F/G` model bases that are non-standard-layout today (`static_assert(!__is_standard_layout(...))`) but were standard-layout under older rules, and `FileCheck` expects `d` packed into tail padding. Dependencies/integration: target triple `armv7k-apple-darwin-watchos` plus `-fdump-record-layouts`; this is ABI policy coverage, not parser semantics. Risks/study notes: easy place for silent ABI drift if frontend layout code starts consulting current language rules instead of frozen platform ABI rules.
