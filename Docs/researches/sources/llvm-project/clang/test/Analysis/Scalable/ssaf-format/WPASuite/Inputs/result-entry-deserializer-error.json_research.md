# Research: sources/llvm-project/clang/test/Analysis/Scalable/ssaf-format/WPASuite/Inputs/result-entry-deserializer-error.json

Source group: `group-005035-233998162bcf`
Grouped report: `Docs/researches/groups/group-005035-233998162bcf_research.md`

## `sources/llvm-project/clang/test/Analysis/Scalable/ssaf-format/WPASuite/Inputs/result-entry-deserializer-error.json`
Mixed-result negative fixture where earlier results are valid but `TagsAnalysisResult` finally has `"tags": "not-an-array"`. It exercises orderly failure when one result in a batch fails deserialization.
