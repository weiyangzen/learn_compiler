# Research: sources/llvm-project/clang/tools/scan-build/share/scan-build/sorttable.js

Source group: `group-006103-8b82071a654b`
Grouped report: `Docs/researches/groups/group-006103-8b82071a654b_research.md`

## `sources/llvm-project/clang/tools/scan-build/share/scan-build/sorttable.js`
Installed JS sorter asset for the legacy Perl `scan-build` reports. It is similar to the Python vendored sorter but this copy also includes a `searchFiles` helper for filename filtering at the end. Integration risk is duplicated, partially divergent frontend logic across Python and Perl report trees.
