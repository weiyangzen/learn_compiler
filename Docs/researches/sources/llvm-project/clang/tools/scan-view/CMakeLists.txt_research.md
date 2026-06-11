# Research: sources/llvm-project/clang/tools/scan-view/CMakeLists.txt

Source group: `group-006103-8b82071a654b`
Grouped report: `Docs/researches/groups/group-006103-8b82071a654b_research.md`

## `sources/llvm-project/clang/tools/scan-view/CMakeLists.txt`
CMake packaging script for the separate `scan-view` tool. It stages the `scan-view` launcher plus Python/UI support files into `bin` and `share/scan-view`, creates a `scan-view` target, and optional install target. Integration role: this is the companion viewer invoked by messages emitted from `report_directory` and legacy scan-build flows. Risk: packaging-only duplication pattern mirrors `scan-build`, so install manifests can drift from runtime expectations.
