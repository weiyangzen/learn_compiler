# Research: sources/llvm-project/clang/test/Analysis/Scalable/ssaf-analyzer/Outputs/all.json

Source group: `group-005035-233998162bcf`
Grouped report: `Docs/researches/groups/group-005035-233998162bcf_research.md`

## `sources/llvm-project/clang/test/Analysis/Scalable/ssaf-analyzer/Outputs/all.json`
Expected combined analyzer output for `lu.json`. It includes three result kinds: `PairsAnalysisResult` with per-entity counts, `TagsAnalysisResult` with deduplicated/sorted tags, and `TagsPairsAnalysisResult` with aggregate counts. Study note: ids are reordered relative to input, so consumers must key by `id_table`, not array position.
