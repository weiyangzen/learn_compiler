# Research: sources/llvm-project/clang/tools/scan-build-py/tests/functional/src/emit-two.c

Source group: `group-006103-8b82071a654b`
Grouped report: `Docs/researches/groups/group-006103-8b82071a654b_research.md`

## `sources/llvm-project/clang/tools/scan-build-py/tests/functional/src/emit-two.c`
Positive analyzer fixture for null dereference: `bad_guy_test` passes a null pointer to `bad_guy`, which dereferences it immediately. Integration role is a straightforward crash/null-deref warning source. Study note: useful for verifying duplicate suppression and multi-bug report counting.
