# Research: sources/llvm-project/clang/test/SemaTemplate/explicit-instantiation-diag-location.cpp

Source group: `group-006094-6a74ef2acbdf`
Grouped report: `Docs/researches/groups/group-006094-6a74ef2acbdf_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/explicit-instantiation-diag-location.cpp`
Purpose: ensures duplicate explicit-instantiation diagnostics point at the prior explicit-instantiation statement, not an earlier implicit use. Key symbols span functions, class templates, variable templates, namespace members, and nested members in `GH21133`; integration is source-location bookkeeping, with study note that this is purely about note attachment quality.
