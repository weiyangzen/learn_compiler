# Research: sources/llvm-project/llvm/lib/Support/SpecialCaseList.cpp

Source group: `group-006389-6ea5993a0c73`
Grouped report: `Docs/researches/groups/group-006389-6ea5993a0c73_research.md`

## `sources/llvm-project/llvm/lib/Support/SpecialCaseList.cpp`
- Parses and queries sanitizer special-case lists, with sections, prefixes, categories, and versioned matching behavior.
- Core types are `RegexMatcher`, `GlobMatcher`, `Matcher`, and `SpecialCaseList::Section::SectionImpl`; v1 uses anchored regexes with `* -> .*`, later versions use `GlobPattern`, and v3+ optionally strips leading `./` for certain path prefixes.
- Risks/study notes: last-match-wins behavior comes from reverse iteration over sections and per-matcher insertion order; glob matching lazily builds prefix/suffix/substring radix indexes, so the first query does extra setup work.
