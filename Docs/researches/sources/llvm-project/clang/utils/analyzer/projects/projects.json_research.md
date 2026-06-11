# Research: sources/llvm-project/clang/utils/analyzer/projects/projects.json

Source group: `group-006137-b3ecbf45afc8`
Grouped report: `Docs/researches/groups/group-006137-b3ecbf45afc8_research.md`

## `sources/llvm-project/clang/utils/analyzer/projects/projects.json`
Manifest of analyzer benchmark/sample projects: each entry pins `name`, `mode`, `source`, `origin`, `commit`, and coarse `size`. Its integration role is to drive project checkout/selection in the analyzer tooling; the main risks are pinned external SHAs going stale or build scripts drifting from upstream project layouts.
