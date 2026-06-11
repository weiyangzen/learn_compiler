# Research: sources/llvm-project/clang/tools/scan-build-py/libscanbuild/resources/sorttable.js

Source group: `group-006103-8b82071a654b`
Grouped report: `Docs/researches/groups/group-006103-8b82071a654b_research.md`

## `sources/llvm-project/clang/tools/scan-build-py/libscanbuild/resources/sorttable.js`
Second copy of the sorttable asset under a different package path, with broadly the same sorter core but an added `searchFiles` function at the end for filename filtering. Integration is unclear from the provided subset, but packaging/tests may rely on one path while runtime copies another. Main risk is duplicated asset forks: behavior can diverge silently because this copy is not byte-identical to the one under `lib/libscanbuild/resources`.
