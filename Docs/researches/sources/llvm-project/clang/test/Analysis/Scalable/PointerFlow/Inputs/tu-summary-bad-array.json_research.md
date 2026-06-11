# Research: sources/llvm-project/clang/test/Analysis/Scalable/PointerFlow/Inputs/tu-summary-bad-array.json

Source group: `group-005035-233998162bcf`
Grouped report: `Docs/researches/groups/group-005035-233998162bcf_research.md`

## `sources/llvm-project/clang/test/Analysis/Scalable/PointerFlow/Inputs/tu-summary-bad-array.json`
Negative SSAF TU-summary input for PointerFlow. `entity_summary.PointerFlow` is an array, but its first top-level element is malformed relative to expected edge-list structure. Purpose is deserializer error coverage for TU summaries.
