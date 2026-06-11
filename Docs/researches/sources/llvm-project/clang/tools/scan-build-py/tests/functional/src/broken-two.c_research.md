# Research: sources/llvm-project/clang/tools/scan-build-py/tests/functional/src/broken-two.c

Source group: `group-006103-8b82071a654b`
Grouped report: `Docs/researches/groups/group-006103-8b82071a654b_research.md`

## `sources/llvm-project/clang/tools/scan-build-py/tests/functional/src/broken-two.c`
Second negative fixture with a syntax error (`int test() { ;`). Used to force analyzer/compile failure in a different way than missing headers. Good for ensuring broken TUs still exercise crash/failure reporting paths.
